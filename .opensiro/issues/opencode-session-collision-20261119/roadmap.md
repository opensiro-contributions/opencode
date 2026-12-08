# OpenCode — reconciled existing Roadmap

## Identity and pins
- Receipt contract: proposal-gate
- Original repository: anomalyco/opencode
- Original HEAD: 150db507851c021a902a25c0cf5333209b6351bf
- Observed at: 2026-12-08
- Accepted Index assessment: https://github.com/opensiro/vsm-harness-index/blob/ac52a10a90a6a2cecc60ca17ada0c6c9d219a124/assessments/op/opencode.md
- Accepted Index commit: ac52a10a90a6a2cecc60ca17ada0c6c9d219a124
- Accepted assessment blob SHA: 8abb15393558c50a354307347fe61c0c2f18ed68
- Accepted review ref: 23ec23f87704439171b7532f7d783fca85ab9861
- Accepted reviewed at: 2026-12-08
- Accepted Profile version: 0.2.4
- Accepted Methodology version: 0.3.8
- Accepted VSM vector: S1=A · S2=C · S3=P · S3*=C · S4=A · S5=—
- Assessment freshness source HEAD: 150db507851c021a902a25c0cf5333209b6351bf
- Assessment source relevance: NO_MATERIAL_DRIFT
- Assessment source evidence: Reviewed 32-commit source delta https://github.com/anomalyco/opencode/compare/23ec23f87704439171b7532f7d783fca85ab9861...150db507851c021a902a25c0cf5333209b6351bf: execute.before/after refactor retains awaited hook and outcome semantics; CodeMode child/gate refactor preserves separate agents and result path; managed config host lookup hardening does not establish ultimate policy ownership. The final CLI change only avoids repainting unchanged screens; no material drift in scoped ownership findings.
- System in focus: First-party OpenCode v2 developer-hosted runtime of concurrently operating coding Sessions in one supported FileAccess Environment, with Core tool-mediated file operations and returned Session input; user, external shell processes, arbitrary plugins, other servers, shared NFS filesystem promises and product maintainers are outside the claimed S2 constructor
- Repository-wide source map: Scope-preserving synchronization against accepted six-function assessment https://github.com/opensiro/vsm-harness-index/blob/ac52a10a90a6a2cecc60ca17ada0c6c9d219a124/assessments/op/opencode.md; source-native targeted recheck of ownership and original feedback, not a fresh exhaustive whole-repository search. Original source at https://github.com/anomalyco/opencode/tree/150db507851c021a902a25c0cf5333209b6351bf; relevant paths [packages/core/src/tool.ts](https://github.com/anomalyco/opencode/blob/150db507851c021a902a25c0cf5333209b6351bf/packages/core/src/tool.ts); [packages/core/src/file-mutation.ts](https://github.com/anomalyco/opencode/blob/150db507851c021a902a25c0cf5333209b6351bf/packages/core/src/file-mutation.ts); [packages/core/src/file-write.ts](https://github.com/anomalyco/opencode/blob/150db507851c021a902a25c0cf5333209b6351bf/packages/core/src/file-write.ts); [packages/core/src/tool/plugin/edit.ts](https://github.com/anomalyco/opencode/blob/150db507851c021a902a25c0cf5333209b6351bf/packages/core/src/tool/plugin/edit.ts); [packages/core/src/permission.ts](https://github.com/anomalyco/opencode/blob/150db507851c021a902a25c0cf5333209b6351bf/packages/core/src/permission.ts); [packages/core/src/tool/plugin/codemode-agents.ts](https://github.com/anomalyco/opencode/blob/150db507851c021a902a25c0cf5333209b6351bf/packages/core/src/tool/plugin/codemode-agents.ts); [packages/core/src/plugin/home-memory.ts](https://github.com/anomalyco/opencode/blob/150db507851c021a902a25c0cf5333209b6351bf/packages/core/src/plugin/home-memory.ts). Prior source survey retained via https://github.com/opensiro-contributions/opencode/blob/27d99bb8e416d61ad91c8360bc4254cbaeb1be3f/.opensiro/issues/opencode-session-collision-20261119/roadmap.md.

## Rights and authority
MIT per current original repository metadata; exact parent and push permission verified; ACTIVE/ALLOW at meta 27d99bb8e416d61ad91c8360bc4254cbaeb1be3f. Prior contributor/formality review is historical; no current public consent or implementation authorization sought. No change to product branch, original Issue, fork Issue, existing publication receipt or draft.

## Existing work / overlap
Historical proposal at [prior canonical receipt](https://github.com/opensiro-contributions/opencode/blob/27d99bb8e416d61ad91c8360bc4254cbaeb1be3f/.opensiro/issues/opencode-session-collision-20261119/roadmap.md), prior [Human](https://github.com/opensiro-contributions/opencode/blob/27d99bb8e416d61ad91c8360bc4254cbaeb1be3f/.opensiro/issues/opencode-session-collision-20261119/issue.md) and [AI](https://github.com/opensiro-contributions/opencode/blob/27d99bb8e416d61ad91c8360bc4254cbaeb1be3f/.opensiro/issues/opencode-session-collision-20261119/constructor-sufficiency.md). Existing original [Issue](https://github.com/anomalyco/opencode/issues/65553) is closed / not_planned at readback on 2026-12-08. [Maintainer feedback](https://github.com/anomalyco/opencode/issues/65553#issuecomment-7478837893): Maintainer closed the original as not planned and gave concrete existing integration points. Historical publication/drafts are immutable evidence, not the current proposal. Current Index re-review https://github.com/opensiro/vsm-harness-index/issues/3855, merged PR https://github.com/opensiro/vsm-harness-index/pull/3866.

Maintainer identifies awaited tool execute before/after, permission evaluate and session synthetic/interrupt. Native lock protects actual mutation; developer plugin can decide admit/defer/handoff and return feedback before acquisition. Accepted S2=C; old proposed S2 constructor is redundant.

## Function ownership
- S1 disposition: A; Native model/tool/session loop; NO_TARGET — existing A/C or scoped parent/bounded absence; no new target in this reconciliation
- S2 disposition: C; Existing awaited hooks, permission and native mutation lock compose S2; NO_TARGET — existing A/C or scoped parent/bounded absence; no new target in this reconciliation
- S3 disposition: P; Human session selection/control returns to operations; NO_TARGET — existing A/C or scoped parent/bounded absence; no new target in this reconciliation
- S3* disposition: C; CodeMode structured fresh-agent independent evidence composition; NO_TARGET — existing A/C or scoped parent/bounded absence; no new target in this reconciliation
- S4 disposition: A; Native home-memory skills adaptation; NO_TARGET — existing A/C or scoped parent/bounded absence; no new target in this reconciliation
- S5 disposition: —; No ultimate identity arbitration established; NO_TARGET — existing A/C or scoped parent/bounded absence; no new target in this reconciliation

## Parallel contribution-on-top review
- Evaluation object: Same-host tool-mediated edits only: developer-composed decision owner, awaited hook before lock, enforceable authorization and later session feedback. No new production capability requested.
- Existing-work overlap: Maintainer identifies awaited tool execute before/after, permission evaluate and session synthetic/interrupt. Native lock protects actual mutation; developer plugin can decide admit/defer/handoff and return feedback before acquisition. Accepted S2=C; old proposed S2 constructor is redundant.
- Our on-top contribution: NO_QUALIFIED_C_TARGET — scoped existing proposal already has C; no new function proposed.
- Incremental benefit: HYPOTHETICAL and unmeasured; no new constructor for already established C.
- Decision scope: Existing case only; construction sufficiency, not product adoption or new outreach.

## Capability priority
- Priority rationale: Existing accepted C falsifies the scoped missing-constructor claim; other functions have no independently evidenced new target in this synchronization.
- Target transition: NO_QUALIFIED_C_TARGET
- Parent mode witness: NONE
- P0: NO_QUALIFIED_C_TARGET — scoped existing proposal already has C; no new function proposed.
- P1 dependencies: No duplicate S2 service. If independently requested, test two eligible sessions, cancellation, permission denial, lock ordering and returned input using current supported tool mode.
- P2 optional: NONE
- Proposed C construction: NO_QUALIFIED_C_TARGET — scoped existing proposal already has C; no new function proposed. No duplicate S2 service. If independently requested, test two eligible sessions, cancellation, permission denial, lock ordering and returned input using current supported tool mode.
- C sufficiency falsifier: Existing scoped native C is the falsifier of prior missing-S2 hypothesis. Broader shell or multi-host coordination outside scope.
- Scenario basis: OBSERVED
- Proposal-stage decision: NO_GO
- Research disposition: NO_USEFUL_CHANGE
- Proposed validation: Same-host tool-mediated edits only: developer-composed decision owner, awaited hook before lock, enforceable authorization and later session feedback. No new production capability requested.
- Validation state: NOT_RUN
- Proposal falsifier: Existing scoped native C is the falsifier of prior missing-S2 hypothesis. Broader shell or multi-host coordination outside scope.

## Implementation options
No duplicate S2 service. If independently requested, test two eligible sessions, cancellation, permission denial, lock ordering and returned input using current supported tool mode.

## Specification and domain alternatives
Reuse current native path before any additional constructor. No new Profile/Skills issue or domain fork warranted by this synchronization.

## Cost experiment
- Cost status: NOT_MEASURED
Native and proposed options must be compared on the same task; no measured cost reduction.

## Delivery and publication
- Result: NO_USEFUL_CHANGE
- External issue: DRAFT — NOT PUBLISHED
- Prior published original: https://github.com/anomalyco/opencode/issues/65553 (closed / not_planned); earlier exact payload and events unchanged. DRAFT refers only to this new research revision; no new external action.
- Next action: No new outreach; retain existing native solution; do not reopen prior proposal solely to seek C.
