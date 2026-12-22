---
name: trademark-check
description: Check a proposed brand, product, company or app name against trademark registers. Use when the user is choosing or shortlisting names, asks whether a name is taken, free or already registered as a trademark, needs Nice classes for goods or services, or wants a trademark clearance search before launch or filing. Also for German requests such as "Ist der Name noch frei?", "Gibt es die Marke schon?" or "Welche Nizza-Klassen brauche ich?". Not for domain names, social media handles or US trademarks.
---

# Trademark check with Marqio

Marqio reads official trademark registers. Its results are a screening, not legal advice.

## Which tool fits

| The user wants | Tool | Account |
|---|---|---|
| To know whether a name already exists as a trademark | `marqio_quick_check` | none |
| Nice classes for an offer | `marqio_suggest_nice_classes` | none |
| Similar marks, by sound and spelling, in chosen classes | `marqio_clearance_search` | yes, paid |
| The progress of a running clearance search | `marqio_get_research_status` | yes |
| The result of an earlier clearance search | `marqio_get_report` | yes |
| Credit balance, free checks left today, prices | `marqio_account_status` | yes |

## Quick check

1. Check one name per call, spelled as the user wrote it.
2. With a list of names, check only the ones the user wants checked. Each new name counts towards a daily limit; `limit` in the result shows how many are left. For more than five names, ask which ones matter most.
3. When the user is still brainstorming, suggest names first and check the shortlist, not every idea.

The quick check covers EU trade marks (EUIPO) and German marks (DPMA). It finds active marks that are identical or, from five letters, differ by one character.

## Nice classes

Pass the offer in one sentence, in the user's words. Suggestions come from keyword matching. Drop classes that do not fit the offer and say why, and ask when the offer could mean two different things, such as an app that is sold or a service that uses an app.

## Reporting results

- Start with the finding: an identical active mark, one that differs by a character, or no such mark.
- For each mark you mention, give office, register number, owner, status and classes from the result, and the source link when there is one.
- Compare the classes of a hit with the user's offer when it is known. Say that this is an indication, not a decision on conflict.
- Say what was not checked. The result lists it in `scope.not_checked`.
- With no hit, say that no identical or nearly identical mark was found in the registers searched. Do not call the name free, available or safe: similar marks, other countries, company names and unregistered rights were not checked.
- If a register did not answer, say so and offer to repeat the check.
- Never add marks, numbers or owners that are not in the result.

## Clearance search

This search costs money from the user's prepaid Marqio credit.

1. Agree on name, Nice classes and scope: EU and Switzerland, or International, which adds the United Kingdom and all WIPO/Madrid marks.
2. Call `marqio_clearance_search` with `confirm: false`. Nothing is charged.
3. Show the user the name, classes, scope, total price and credit balance from the quote, and ask whether to start.
4. Call it again with `confirm: true` and the `quote_id` only after the user has agreed to that price in this conversation. An earlier general request such as "run whatever is needed" is not agreement to a price. If name, classes or scope change, get a new quote.
5. If the result has the status `in_progress`, use `marqio_get_research_status` with the `job_id`.

If the credit is not enough, give the top-up link from the result and stop. Mention the clearance search as an option when the user is about to launch or file; do not repeat it after they have declined.

Report the verdict together with the marks and reasons behind it. For a decision on use or filing, refer the user to a trademark lawyer.
