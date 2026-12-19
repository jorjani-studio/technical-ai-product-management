# Model, reasoning effort and resource optimization

**Governing objective:** use the minimum sufficient model, reasoning effort, tool resources and context needed for required quality and reliability. Optimize total resource consumption, including likely rework; never trade away acceptance, security, factual verification or material accuracy merely to reduce token use.

## Operating rule
Before a substantial bounded activity or material change in complexity, assess the task's reasoning demands, ambiguity, risk/impact of error, quality and acceptance criteria, context size, tool/access requirements and likely rework. Choose the lowest sufficient available capability and reasoning effort. Give the owner a concise recommendation when starting substantial work, or when changing model/effort would materially improve efficiency or quality. If the actual selectable models/settings are known, name the recommended one and effort; if not, use capability and effort tiers and state the limitation. Do not assume a particular model exists or that the current setting is visible. Do not claim to switch models unless the platform permits it and the switch actually occurred. Where only the owner can switch, request the switch only when material; otherwise continue within available capability if safe. If quality cannot be met, checkpoint and stop affected work pending capability/access.

| Illustrative activity | Starting capability/effort |
|---|---|
| Routine repository/status/approved-decision maintenance | Lightweight/low |
| Targeted synthesis and standard implementation | Lightweight to medium |
| Research comparison or nontrivial integration | Medium; higher if evidence/risk warrants |
| Strategic analysis, architecture, ambiguous or high-risk decisions | High or stronger if justified |
| Independent validation | Match risk and acceptance; deterministic checks may be lightweight, complex semantic review may require high reasoning |

These are starting guidelines, not fixed model assignments. Model capability and reasoning effort are distinct, and tools/context capacity may be decisive.

## Dynamic adjustment
Check the result against acceptance criteria. Escalate only when complexity, uncertainty, errors, tool limitations, context size, or risk warrants stronger capability; do not repeatedly attempt a failing low-capability approach. De-escalate when complex work finishes or simpler increments remain. Batch routine maintenance under existing authorization, not a model-selection discussion per message. Where a switch interrupts continuity, persist a verified checkpoint first when practicable. Multi-agent allocation follows the same principle, subject to authorization/access and integration risk.

## Evidence and recording
Use existing activity/session context, not a new mandatory register. For material recommendations or changes, record a concise activity reference, recommended tier/model and effort (if known), rationale, quality/risk constraint, and actual model/effort/usage only if observable and relevant. Record any escalation or lowered effort and outcome when material. Avoid fabricated token counts, price estimates or claimed savings; distinguish actual platform-reported usage from estimates labeled as such, and unavailable metrics. Limit reads to relevant authoritative records, reuse verified context safely, avoid redundant summaries and needless repeated tool calls. Do not sacrifice necessary evidence, checkpointing, independent review or validation to save resources.

## Acceptance
The agent recommends lighter capability for routine work, stronger capability when required, and de-escalation when appropriate; it explains material changes succinctly, protects quality and avoids needless owner intervention. Tests compare observed context retrieval, relevant file/section counts, model/effort when available, token usage only when measurable, outcome correctness, rework and owner interventions. No model/vendor hardcoded in protocol; tests may name actual tools used.
