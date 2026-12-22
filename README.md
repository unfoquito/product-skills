<img src=".claude-plugin/icon.png" width="58" height="58" alt="Foquito">

# Product Skills

Three standalone skills for small teams using Codex or Claude Code. Bring meeting notes, a customer request or a product promise. Each skill works on its own and returns a draft in chat.

| When you need to… | Use | You get |
| --- | --- | --- |
| Tell a proposal from a commitment | [meeting-to-decisions](skills/meeting-to-decisions/SKILL.md) | Decisions with speakers, open questions and commitments |
| Decide what to build first | [scope-feature](skills/scope-feature/SKILL.md) | A recommendation, the smallest useful change and a reason to reconsider |
| Name a guarantee that must hold | [define-invariants](skills/define-invariants/SKILL.md) | The promise, evidence of approval and a pair of checks |

## Install

### Codex

Paste this request into Codex. To try a different skill, replace the last folder name with one from the table.

```text
$skill-installer install https://github.com/unfoquito/product-skills/tree/main/skills/meeting-to-decisions
```

For a project-only install, copy the folder into `.agents/skills/` in that project. Start a new session.

### Claude Code

Run this in Claude Code to install all three.

```text
/plugin install product-skills --marketplace unfoquito/product-skills
```

Invoke a skill with `/product-skills:meeting-to-decisions`. To try a single skill instead, copy its folder into `.claude/skills/` in a project and use `/meeting-to-decisions`.

## Try it on one decision

Paste these fictional workshop notes after the invocation.

> What did we decide? Who is doing what?
>
> 10:04 Sam, support — Order 71 got two emails. I sent you the customer's message.
>
> 10:06 Kim, sales — Forwarding Sam's message about order 71. Can we pause all ticket sales?
>
> 10:08 Tao, product lead — Keep sales open. For this workshop I approve exactly one seat per paid order, including retries.
>
> 10:11 Sam — I'll compare the seat records with payments on Thursday.

Tao kept sales open and confirmed the seat rule for this workshop. Sam owns Thursday's check. One forwarded report and two emails leave the actual number of seats unknown.

Try `define-invariants` on the same notes. What evidence would distinguish a duplicate email from a second seat? Try `scope-feature` with Kim's request. What would justify pausing sales?

These skills include instructions and metadata. They run without a separate service. Your assistant's data and tool settings still apply.

[MIT license](LICENSE) · unfoquito
