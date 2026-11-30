# Portal submission

## Category

Builder -> Intelligent Contract

## Description (English, under 1,000 characters)

SLA Uptime Credit Adjudicator is a reusable GenLayer primitive for machine-to-machine service contracts. A buyer registers a claim with the vendor's public status page, the uptime the contract requires (basis points) and an explicit inclusive billing interval. Anyone can trigger adjudication. Validators independently fetch the status page and extract the reporting period it actually covers plus minutes of unavailability; deterministic contract code then verifies that coverage matches the registered interval, computes uptime = ((total_minutes - downtime) * 10000) // total_minutes, and maps it onto the frozen sla-credit-v1 schedule (10% / 25% / 50% of the monthly fee). Unreadable or contradictory reports, mismatched or unknown coverage, and downtime longer than the interval fail closed to REVIEW_REQUIRED instead of pricing a credit. An unreadable source only validates when the leader returns the complete fail-closed payload. Other contracts consume is_credit_owed(claim_id) to release escrow or accrue a credit. Ships source, 18 direct-mode tests covering matching, mismatched and unknown coverage, an SLA policy and a status-page example.

## Live evidence

- Repository: https://github.com/Fan-Yu0/sla-credit-adjudicator
- Status page judged: examples/service-status.md
- Policy: examples/sla-policy.md
- Contract: `0xBa500e539f8a27b8d9ad3a08dBb8F8cDb617aA9a`
- Deploy transaction: `0x8117c5462ea4dd53e73f5addb45a67e166289f5a50c8c80caae59231cc455de1`
- Explorer: https://explorer-studio.genlayer.com/address/0xBa500e539f8a27b8d9ad3a08dBb8F8cDb617aA9a
- Register transaction: `0x5d232a7a8200a5e68b44e7dccae4fb77c688c705bd56d7519f3290c43caa076f`
- Assessment transaction: `0x15ee43b5998f1e49df485a21c2a27b589a7619a54304c59d08e7d0d304a7d3a3`
- Live result: decision `TIER_1` (2), coverage `2026-11-01..2026-11-30` matched (status 1), uptime `9980` bps, downtime `86` minutes of `43200`, credit `1000` bps, `is_credit_owed = true`

## Reviewer checklist

- Persistent state with a clear lifecycle (draft / assessed / withdrawn).
- Publisher-only withdrawal; permissionless re-assessment.
- Validators independently re-fetch the status page and re-extract its coverage.
- The claim binds to real start/end dates; days are derived on-chain, not caller-supplied.
- Coverage mismatch/unknown, unreadable evidence, contradiction or impossible downtime fails closed to review.
- Source, tests and documentation are public.
