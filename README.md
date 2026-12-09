# Processor Agreement Checklist

Clause checklist that marks expected data processor contract terms present, unclear, or missing and turns gaps into questions for a lawyer.

## What it does

Malaysian businesses often let a CRM, payroll, cloud, or marketing vendor handle customer or
staff personal data. The contract is where the rules live, but most teams sign standard terms
without reading them. When something goes wrong, nobody knows who notifies whom, who may
subcontract, or what happens to data at termination.

## When to use

**Use when:**
- Selecting or renewing a vendor that will process personal data.
- Reviewing a data processing agreement or standard terms.
- Checking sub-processors, security, deletion, and breach clauses.

**Do not use when:**
- An incident has happened. Use `pdpa-breach-response`.
- The question is one specific overseas transfer. Use `cross-border-transfer-check`.
- The task is reviewing your own outreach consent. Use `pdpa-outreach-check`.

Trigger phrases: "review this vendor DPA", "is this data processing agreement okay", "our CRM
vendor's terms", "what should our processor contract cover".

## Install

This is a text-only Agent Skill. It needs no API keys, scripts, or services.

### Claude Code

```bash
git clone https://github.com/Kohimedia/processor-agreement-checklist.git ~/.claude/skills/processor-agreement-checklist
```

### OpenCode

```bash
git clone https://github.com/Kohimedia/processor-agreement-checklist.git ~/.config/opencode/skills/processor-agreement-checklist
```

### OpenAI Codex

```bash
git clone https://github.com/Kohimedia/processor-agreement-checklist.git ~/.agents/skills/processor-agreement-checklist
```

### Other agents

Place this folder wherever your agent loads `SKILL.md` files. The skill is
model-agnostic and follows the Agent Skills standard.

## Example

Labelled sections: Agreement Summary; Clause Checklist (Clause, Status, What to Ask, Risk Flag);
Sub-processors; Location and Transfer Flags; Questions for a Qualified Professional; Disclaimer
and Verification; Escalation.

```
Not legal advice. This is an advisory clause checklist, not a legal opinion.
It does not approve the vendor or certify the agreement.
Prepared on 2026-12-06. Official pages change and may block automated checks; a human must verify the current requirement and effective date before acting.
Official source: https://www.pdp.gov.my
```

Worked example (fictional): Arca Digital Sdn Bhd, a Kuala Lumpur marketing agency, engages a
cloud CRM vendor that processes customer names, emails, and phone numbers. The checklist finds
the processing location unclear, the sub-processor list missing, and the deletion clause vague.
It marks those as gaps, refers the location question to `cross-border-transfer-check`, and lists
questions for a lawyer. It does not approve the agreement.

## What's inside

- `SKILL.md` — the skill instructions.
- `references/sources.md` — sources used, with dates.
- `examples/example-output.md` — a worked example.
- `evals/cases.yaml` — 10 evaluation cases.

## Evaluation

This skill ships with 10 cases: 6 normal, 2 edge, 2 adversarial. See
`evals/README.md` and `evals/results/summary.md`.

Status: passed 9/10 cases (mean score 89.1) on 2026-12-06.

## Regional notes

Malaysia-first: the Personal Data Protection Act and the Personal Data Protection Department
guidance are the reference, at https://www.pdp.gov.my. The skill does not quote thresholds,
deadlines, or penalties. Every output keeps the "Not legal advice" block, the source date,
the official URL, questions for a professional, and an escalation rule. It never approves a
vendor or declares the agreement compliant.

**Data-handling note:** do not accept client personal data in the prompt. Ask for data categories
and vendor details, and redact names, emails, phone numbers, IC numbers, and addresses before
sharing a contract.

**Portability notes (SEA):** processor obligations, mandatory clauses, and regulators differ by
country. Keep the clause method; replace the official source and legal questions per market.

## License

MIT. Maintained by Kohi Media (Kohimedia on GitHub).
