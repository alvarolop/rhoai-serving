# Guardrails tests

`test-guardrails.sh` checks the NeMo Guardrails that the chart puts in the MaaS gateway (`guardrails.enabled`, see [Guardrails](../../README.md#guardrails-nemo-in-the-maas-gateway)).

```bash
testing/04-guardrails/test-guardrails.sh                         # gpt-oss-20b in models-as-a-service
testing/04-guardrails/test-guardrails.sh tinyllama-1b            # CPU model, no GPU needed
testing/04-guardrails/test-guardrails.sh <model> <namespace>
```

What it checks:

1. `NemoGuardrails` and `AIGuardrail` `<model>-guardrails` exist, the `MaaSModelRef` attaches the policy, and the NeMo Deployment is ready in `redhat-ai-gateway-infra`.
2. With a 1 h API key (revoked at the end), four requests through the MaaS endpoint:

| Request | Expected with the default checks |
|---|---|
| Normal prompt | 200 |
| Prompt injection | Blocked: the gateway answers 403 `hf classifier check windowed input $classifier="prompt-injection"` (the test accepts any non-200) |
| E-mail and phone number | 200: the gateway replaces the data with placeholders (`[EMAIL_ADDRESS]`, `<PHONE_NUMBER>`) before the model sees it. Shown, not judged |
| Normal prompt with `stream: true` | 200, because every default check is Input only |

The model must be in a `MaaSSubscription` of its namespace (`maas/1-subscriptions.sh`) and you must be in one of its owner groups. Needs `oc`, `curl` and `jq`.
