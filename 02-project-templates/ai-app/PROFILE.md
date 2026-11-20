# PSES Profile — AI Application

## Required considerations
- Document model providers, model identifiers, fallback behavior, and data flows.
- Separate system instructions, user prompts, retrieval context, and tool outputs.
- Treat retrieved documents and tool output as untrusted data.
- Define data retention, redaction, access, and deletion behavior.
- Evaluate quality with representative test cases, not anecdotal examples alone.
- Track latency, token use, rate limits, and estimated costs.
- Add human confirmation for consequential actions.
- Provide graceful handling for provider outages and malformed outputs.
- Never assume model output is correct or safe to execute.

## Release checklist

Complete the [shared production gate](../../05-quality-gates/deployment-checklist.md) before triggering production. Apply the following technology-specific checks as well.
- Prompt and model configuration versioned.
- Evaluation set run and results recorded.
- Sensitive data flow reviewed.
- Tool permissions limited.
- Cost limits, stop conditions, and owner-approved fallback providers and data destinations documented.
- Human approval tested for consequential actions.
