# Credit cards

| Card | Bank | Holder | Cut-off day | Due day | Used for |
|---|---|---|---|---|---|
| BAC Millas | BAC | TODO | TODO | TODO | TODO |
| BAC Gasolina | BAC | TODO | TODO | TODO | fuel |
| BP | Banpaís | TODO | TODO | TODO | TODO |
| Lafise ORO D'TODO | Lafise | TODO | TODO | TODO | TODO |

Days of the month only. No card numbers, limits or balances here.

## Monthly close
Use the `household-cards` skill. Each bank's statement has its own format; the skill parses it, reconstructs the balance, runs the tie-out gates, and appends the cycle to the tracker. See `docs/monthly-close.md`.

## Terms
- Fecha de corte - statement cut-off.
- Saldo al corte - balance at cut-off.
- Pago de contado - full payment that avoids interest.
- Pago mínimo - minimum payment.
- Cupo disponible - available credit.
