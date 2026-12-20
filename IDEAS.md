# PolicyUniverse — improvement backlog

Scratch notes, not a roadmap. Captured 2026-12-19 while rebuilding the updater
on the AWS Service Reference API (#192) and bumping the lint pins (#193).

Nothing here is implemented. Measurements were taken on the `#192` branch —
477 services, 24037 actions, `data.json` at 12.8 MB — so re-measure before
trusting a number. Each item says whether it was **verified** against a running
repro or is **speculative**.

---

## 1. `is_internet_accessible()` misses the org-level condition keys

**Verified.** `statement.py` hardcodes twelve condition keys. It handles
`aws:SourceAccount` and `aws:PrincipalOrgID` but not their org-level siblings,
so a resource policy hardened the way AWS's own confused-deputy guidance
recommends is reported as internet-accessible.

```python
from policyuniverse.statement import Statement

def check(key, value):
    return Statement(dict(
        Effect="Allow", Principal="*", Action=["s3:GetObject"], Resource="*",
        Condition={"StringEquals": {key: value}},
    )).is_internet_accessible()

check("aws:PrincipalOrgID", "o-xxxxxxxxxx")         # False  <- correct
check("aws:SourceOrgID", "o-xxxxxxxxxx")            # True   <- false positive
check("aws:PrincipalIsAWSService", "true")          # True   <- false positive
```

Also missing: `aws:SourceOrgPaths`, `aws:PrincipalServiceName`.
(`aws:ResourceOrgID` / `aws:ResourceOrgPaths` are a separate question — in a
*resource* policy they are close to tautological, so think before adding them.)

The real problem is not the three missing strings, it is that the set is
hardcoded. `data.json` now carries every condition key AWS defines, so
membership could be derived; only the *semantics* — does this key constrain the
caller? — need maintaining by hand.

Highest value item on this list: it is a correctness bug in the headline API,
the repro above is already written, and the change is contained.

## 2. Import cost

**Verified.**

```
data.json    12.8 MB
import       0.336 s
retained     32.6 MB
```

That is the cost of `from policyuniverse.arn import ARN` to parse one ARN.
`__init__.py` eagerly parses the whole file and builds two structures, and
`all_permissions` and `_action_categories` have identical key sets (24037
each) — one is redundant with the other's keys.

This is getting worse on its own: AWS added ~8700 actions between 2023 and
2026. Options worth comparing:

- PEP 562 lazy module `__getattr__`, so the ARN/Statement path never touches
  `data.json`.
- Ship a precomputed compact index (action -> category) next to the
  human-readable JSON, and parse that instead.
- Drop `all_permissions` in favour of a view over the category dict's keys.

Repro:

```python
import time, tracemalloc
tracemalloc.start(); t = time.perf_counter()
import policyuniverse
print(time.perf_counter() - t, tracemalloc.get_traced_memory())
```

## 3. Data the Service Reference API publishes and `data.json` drops

**Verified** against `https://servicereference.us-east-1.amazonaws.com/v1/s3/s3.json`.
Now that #192 reads this API, all of it is one field away.

- **Resource types with real ARN formats** (477 services). Would let `ARN`
  validate against actual shapes instead of regex-guessing, and answer "which
  resource types does `s3:GetObject` apply to?". Strictly better than the
  single legacy service-level `arn_format`, which #192 only carries forward.
- **Condition keys with types** (`String`, `ArrayOfString`, …). Enables
  catching `StringEquals` applied to an array-valued key — a real and silent
  policy bug.
- **`Operations -> AuthorizedActions`** — the API-call-to-IAM-action map. For
  s3 alone: 198 operations, 175 with authorized actions, 39 needing more than
  one action, and **34 spanning more than one service**. This answers *"what
  IAM actions does `boto3.client('s3').copy_object()` actually require?"*,
  including the cross-service dependencies people normally discover from an
  AccessDenied in production. Nothing packages this well today. Most
  interesting thing in the dataset.
- **`SDK` method names** ride along in the same structure (boto3 method ->
  action), which is what makes the above usable from a traceback.
- **`Annotations.Properties.IsDataPlane`** distinguishes control plane from
  data plane. The five-way category system flattens this away.

Schema change, so it needs a deprecation story for downstream consumers
(Repokid, Aardvark, CloudTracker, Parliament).

## 4. Smaller things, found while reading

- **`minimize_policy` prints to stdout.** `Start size: 157. End size: 157` and
  `Action is a denied prefix. Action: s3:getobject` go to `print()`, not
  `logger`. A library should not write to its caller's stdout. **Verified.**
- **It rebuilds a prefix set over all 24037 permissions on every call** —
  0.22 s to minimize a two-action policy. Cacheable. **Verified.**
- **Minification is getting less effective as the namespace densifies.** More
  actions are now prefixes of other actions, so fewer can be shortened; the
  157 -> 157 above is the algorithm hitting its limit, not a bug. Worth
  measuring over time and saying so in the README, since the feature's value
  is eroding. **Speculative** beyond the single case measured.
- `_get_desired_actions_from_statement` raises a bare `Exception`.
- No `py.typed`, zero annotations, no `pyproject.toml` (setup.py only).
- `data.json` is keyed by service *display name*, which churned for 15
  services in #192. There is no public accessor by prefix; something like
  `policyuniverse.services.get("s3")` would decouple callers from AWS
  marketing renames.

## 5. Bigger swings

- **Permission-level policy diffing.** `Policy.diff(other)` expressed as
  effective permissions rather than text: "adds `s3:DeleteBucket` for 4
  principals." Downstream tools reimplement this on top of policyuniverse
  already, usually badly.
- **A CLI.** The package has no entry point. `policyuniverse check policy.json`
  as a pre-commit hook would reach people who do not want to adopt Parliament.
- **Staleness as a first-class signal.** Record the Service Reference
  `Version` and fetch date *inside* `data.json`, and add a CI job that diffs
  live AWS against the shipped copy and fails past a threshold. The data sat
  untouched from 2023-11 to 2026-12 because nothing was watching — the updater
  badge stayed green while the workflow quietly produced nothing. A freshness
  assertion would have caught that; a green badge did not.
- **Resource Control Policies.** AWS shipped RCPs in late 2024 and `Policy` /
  `Statement` do not model them. They are also the one policy type that can
  make a resource policy's `Principal: *` genuinely safe, which loops back to
  item 1.
- **Condition-aware reachability.** `is_internet_accessible()` is a boolean. A
  `trust_boundary()` returning the set of principals that can actually reach
  the resource would be more useful, and would make item 1's class of bug
  visible instead of silent.

---

## Suggested order

1. Item 1 — correctness bug, repro written, contained.
2. Item 4's stdout/logging and bare-`Exception` fixes — trivial, no API change.
3. Item 2 — import cost, before the dataset grows again.
4. Item 3's operations map — the genuinely novel capability.
