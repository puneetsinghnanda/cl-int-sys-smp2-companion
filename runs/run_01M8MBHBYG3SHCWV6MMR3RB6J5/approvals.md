---
schema: approvals.v1
run_id: run_01M8MBHBYG3SHCWV6MMR3RB6J5
---

## G-escalate-req-a1 · required role: tech_lead
kind: escalation
Artifact: artifacts/HMS-29/run_01M8MBHBYG3SHCWV6MMR3RB6J5/req.md (sha256 52801b82aad00427f5adc5cb1d2598f3a429c868a102360db811abac8616ec14)
Reason for gate: overall quality came out low (no reviewer score)
decision: approve
comment: req.md passed every hard gate; the escalation is only because the reviewer stalled twice (600 s watchdog), not a content problem. Approved to continue the B1 baseline run.
<!-- signature block written by `tsl gate` - do not edit -->
<!-- tsl:signature-begin G-escalate-req-a1 -->
```json
{
  "action": null,
  "approved_at": "2026-11-30T03:39:13Z",
  "approver": "eng-1df5",
  "artifacts": [
    {
      "attempt": 1,
      "sha256": "52801b82aad00427f5adc5cb1d2598f3a429c868a102360db811abac8616ec14",
      "step": "req"
    }
  ],
  "comment_sha256": "6ed3788503c4307fc99c6f87b75b6a4d91e36c42280d6a001aed293e1e9179d8",
  "decision": "approve",
  "gate": "G-escalate-req-a1",
  "key_id": "key_01M77FBDN0DQ96SZ33BBPACWN4",
  "kind": "escalation",
  "role": "tech_lead",
  "run_id": "run_01M8MBHBYG3SHCWV6MMR3RB6J5",
  "schema": "approval-signature.v1",
  "self_approved": true,
  "signature": "cXCGLQk0st2sX-8U0_Ywth7ialxj7UDGMaGwFPk0dpizHRV64KRFQ_dTMWwW6OAFBxGfhbLJn0OKUz34K5w2AA",
  "system": "SYS-SMP2"
}
```
<!-- tsl:signature-end G-escalate-req-a1 -->
