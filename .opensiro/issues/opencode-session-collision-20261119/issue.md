# OpenCode — NO_QUALIFIED_C_TARGET (Opensiro roadmap)

**PLAN_ONLY · proposal-stage NO_GO · research NO_USEFUL_CHANGE · DRAFT — NOT PUBLISHED**

**One-sentence proposal:** NO_QUALIFIED_C_TARGET — scoped existing proposal already has C; no new function proposed.

**Canonical decision receipt:** [roadmap.md](roadmap.md) — source of truth

**Technical companion:** [constructor-sufficiency.md](constructor-sufficiency.md)

**Working fork:** opensiro-contributions/opencode

**Case:** .opensiro/issues/opencode-session-collision-20261119/ on opensiro/meta


## 1. Why Opensiro and central accepted VSM assessment

Opensiro researches whether source-native VSM-informed constructors improve engineering and reuse; cost reduction is not proven.

> **ACCEPTED HISTORICAL INDEX — not current-HEAD grades or proposed after-states**
>
> **S1=A · S2=C · S3=P · S3*=C · S4=A · S5=—**
>
> [Accepted assessment](https://github.com/opensiro/vsm-harness-index/blob/ac52a10a90a6a2cecc60ca17ada0c6c9d219a124/assessments/op/opencode.md), blob 8abb15393558c50a354307347fe61c0c2f18ed68, source 23ec23f87704439171b7532f7d783fca85ab9861, reviewed 2026-12-08, Profile 0.2.4 / Methodology 0.3.8.

**Repository-wide audit:** Scope-preserving synchronization against accepted six-function assessment https://github.com/opensiro/vsm-harness-index/blob/ac52a10a90a6a2cecc60ca17ada0c6c9d219a124/assessments/op/opencode.md; source-native targeted recheck of ownership and original feedback, not a fresh exhaustive whole-repository search. Original source at https://github.com/anomalyco/opencode/tree/150db507851c021a902a25c0cf5333209b6351bf; relevant paths [packages/core/src/tool.ts](https://github.com/anomalyco/opencode/blob/150db507851c021a902a25c0cf5333209b6351bf/packages/core/src/tool.ts); [packages/core/src/file-mutation.ts](https://github.com/anomalyco/opencode/blob/150db507851c021a902a25c0cf5333209b6351bf/packages/core/src/file-mutation.ts); [packages/core/src/file-write.ts](https://github.com/anomalyco/opencode/blob/150db507851c021a902a25c0cf5333209b6351bf/packages/core/src/file-write.ts); [packages/core/src/tool/plugin/edit.ts](https://github.com/anomalyco/opencode/blob/150db507851c021a902a25c0cf5333209b6351bf/packages/core/src/tool/plugin/edit.ts); [packages/core/src/permission.ts](https://github.com/anomalyco/opencode/blob/150db507851c021a902a25c0cf5333209b6351bf/packages/core/src/permission.ts); [packages/core/src/tool/plugin/codemode-agents.ts](https://github.com/anomalyco/opencode/blob/150db507851c021a902a25c0cf5333209b6351bf/packages/core/src/tool/plugin/codemode-agents.ts); [packages/core/src/plugin/home-memory.ts](https://github.com/anomalyco/opencode/blob/150db507851c021a902a25c0cf5333209b6351bf/packages/core/src/plugin/home-memory.ts). Prior source survey retained via https://github.com/opensiro-contributions/opencode/blob/27d99bb8e416d61ad91c8360bc4254cbaeb1be3f/.opensiro/issues/opencode-session-collision-20261119/roadmap.md.

| Function / role | Historical Index state | Source-backed owner / closure | Priority |
| --- | --- | --- | --- |
| **S1 · Operations** | A | Native model/tool/session loop | NO_TARGET — existing A/C or scoped parent/bounded absence; no new target in this reconciliation |
| **S2 · Coordination** | C | Existing awaited hooks, permission and native mutation lock compose S2 | NO_TARGET — existing A/C or scoped parent/bounded absence; no new target in this reconciliation |
| **S3 · Current management** | P | Human session selection/control returns to operations | NO_TARGET — existing A/C or scoped parent/bounded absence; no new target in this reconciliation |
| **S3* · Independent review** | C | CodeMode structured fresh-agent independent evidence composition | NO_TARGET — existing A/C or scoped parent/bounded absence; no new target in this reconciliation |
| **S4 · Future adaptation** | A | Native home-memory skills adaptation | NO_TARGET — existing A/C or scoped parent/bounded absence; no new target in this reconciliation |
| **S5 · Identity/policy** | — | No ultimate identity arbitration established | NO_TARGET — existing A/C or scoped parent/bounded absence; no new target in this reconciliation |

A/C/P/A(P)/C(P)/—/? are ownership categories, not quality ranks. A autonomous, C composable, P legitimate parent mode, composite separately evidenced parent mode, — bounded absence, ? unresolved.

**Priority rationale:** Existing accepted C falsifies the scoped missing-constructor claim; other functions have no independently evidenced new target in this synchronization.

**Deliberate exclusions / methodology challenge:** First-party OpenCode v2 developer-hosted runtime of concurrently operating coding Sessions in one supported FileAccess Environment, with Core tool-mediated file operations and returned Session input; user, external shell processes, arbitrary plugins, other servers, shared NFS filesystem promises and product maintainers are outside the claimed S2 constructor No new grading or unsupported intent.

**Contributor / maintainer interests:** [Feedback](https://github.com/anomalyco/opencode/issues/65553#issuecomment-7478837893): Maintainer closed the original as not planned and gave concrete existing integration points.


## 2. Selected construction hypothesis and operator outcome

**Target transition:** NO_QUALIFIED_C_TARGET

**Function-specific disturbance:** Same-host tool-mediated edits only: developer-composed decision owner, awaited hook before lock, enforceable authorization and later session feedback. No new production capability requested.

**Proposed C capability (P0):** NO_QUALIFIED_C_TARGET — scoped existing proposal already has C; no new function proposed.

**Best native operator alternative:** Maintainer identifies awaited tool execute before/after, permission evaluate and session synthetic/interrupt. Native lock protects actual mutation; developer plugin can decide admit/defer/handoff and return feedback before acquisition. Accepted S2=C; old proposed S2 constructor is redundant.

**Expected user benefit:** Hypothetical only; native reuse preferred where equivalent; no utility claim.

**Architectural sufficiency argument:** No duplicate S2 service. If independently requested, test two eligible sessions, cancellation, permission denial, lock ordering and returned input using current supported tool mode. NONE


## 3. Existing native work versus missing construction

**Track A — native coverage:** Maintainer identifies awaited tool execute before/after, permission evaluate and session synthetic/interrupt. Native lock protects actual mutation; developer plugin can decide admit/defer/handoff and return feedback before acquisition. Accepted S2=C; old proposed S2 constructor is redundant. [packages/core/src/tool.ts](https://github.com/anomalyco/opencode/blob/150db507851c021a902a25c0cf5333209b6351bf/packages/core/src/tool.ts); [packages/core/src/file-mutation.ts](https://github.com/anomalyco/opencode/blob/150db507851c021a902a25c0cf5333209b6351bf/packages/core/src/file-mutation.ts); [packages/core/src/file-write.ts](https://github.com/anomalyco/opencode/blob/150db507851c021a902a25c0cf5333209b6351bf/packages/core/src/file-write.ts); [packages/core/src/tool/plugin/edit.ts](https://github.com/anomalyco/opencode/blob/150db507851c021a902a25c0cf5333209b6351bf/packages/core/src/tool/plugin/edit.ts); [packages/core/src/permission.ts](https://github.com/anomalyco/opencode/blob/150db507851c021a902a25c0cf5333209b6351bf/packages/core/src/permission.ts); [packages/core/src/tool/plugin/codemode-agents.ts](https://github.com/anomalyco/opencode/blob/150db507851c021a902a25c0cf5333209b6351bf/packages/core/src/tool/plugin/codemode-agents.ts); [packages/core/src/plugin/home-memory.ts](https://github.com/anomalyco/opencode/blob/150db507851c021a902a25c0cf5333209b6351bf/packages/core/src/plugin/home-memory.ts)

**Track B — independent on-top C construction:** NO_QUALIFIED_C_TARGET — scoped existing proposal already has C; no new function proposed. No duplicate S2 service. If independently requested, test two eligible sessions, cancellation, permission denial, lock ordering and returned input using current supported tool mode.

**Distinctness and falsifier:** Existing scoped native C is the falsifier of prior missing-S2 hypothesis. Broader shell or multi-host coordination outside scope.

Historical proposal at [prior canonical receipt](https://github.com/opensiro-contributions/opencode/blob/27d99bb8e416d61ad91c8360bc4254cbaeb1be3f/.opensiro/issues/opencode-session-collision-20261119/roadmap.md), prior [Human](https://github.com/opensiro-contributions/opencode/blob/27d99bb8e416d61ad91c8360bc4254cbaeb1be3f/.opensiro/issues/opencode-session-collision-20261119/issue.md) and [AI](https://github.com/opensiro-contributions/opencode/blob/27d99bb8e416d61ad91c8360bc4254cbaeb1be3f/.opensiro/issues/opencode-session-collision-20261119/constructor-sufficiency.md). Existing original [Issue](https://github.com/anomalyco/opencode/issues/65553) is closed / not_planned at readback on 2026-12-08. [Maintainer feedback](https://github.com/anomalyco/opencode/issues/65553#issuecomment-7478837893): Maintainer closed the original as not planned and gave concrete existing integration points. Historical publication/drafts are immutable evidence, not the current proposal. Current Index re-review https://github.com/opensiro/vsm-harness-index/issues/3855, merged PR https://github.com/opensiro/vsm-harness-index/pull/3866.

## 4. Priorities and minimum sufficient result

- **P0:** NO_QUALIFIED_C_TARGET — scoped existing proposal already has C; no new function proposed.
- **P1:** No duplicate S2 service. If independently requested, test two eligible sessions, cancellation, permission denial, lock ordering and returned input using current supported tool mode.
- **P2:** NONE

**Proposed C-sufficiency verdict:** ALREADY_SHIPPED


## 5. Proposed acceptance and stop gates

**Future positive test:** Same-host tool-mediated edits only: developer-composed decision owner, awaited hook before lock, enforceable authorization and later session feedback. No new production capability requested.

**Future negative test:** Existing scoped native C is the falsifier of prior missing-S2 hypothesis. Broader shell or multi-host coordination outside scope.

**Proposed falsifier:** Existing scoped native C is the falsifier of prior missing-S2 hypothesis. Broader shell or multi-host coordination outside scope.

**Validation state:** NOT_RUN


## 6. Independent paths

**Original-native contribution:** No new outreach; retain existing native solution; do not reopen prior proposal solely to seek C.

**Profile / Skills:** No additional methodology change identified in this scoped reconciliation.

**Domain fork:** NONE


## 7. Cost hypothesis

Cost status: NOT_MEASURED. Compare equivalent native and composed tasks; no savings asserted.

## 8. Decision / handoff

**Proposal-stage decision:** NO_GO

**Research disposition:** NO_USEFUL_CHANGE

**Decision reason / next permitted step:** Maintainer identifies awaited tool execute before/after, permission evaluate and session synthetic/interrupt. Native lock protects actual mutation; developer plugin can decide admit/defer/handoff and return feedback before acquisition. Accepted S2=C; old proposed S2 constructor is redundant. No new outreach; retain existing native solution; do not reopen prior proposal solely to seek C.

**Agent/developer handoff:** [constructor-sufficiency.md](constructor-sufficiency.md) and [roadmap.md](roadmap.md)

**Rights and publication:** MIT per current original repository metadata; exact parent and push permission verified; ACTIVE/ALLOW at meta 27d99bb8e416d61ad91c8360bc4254cbaeb1be3f. Prior contributor/formality review is historical; no current public consent or implementation authorization sought. No change to product branch, original Issue, fork Issue, existing publication receipt or draft.

**AI disclosure:** AI-assisted static review; native tests and independent review not claimed.
