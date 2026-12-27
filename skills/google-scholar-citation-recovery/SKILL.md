---
name: google-scholar-citation-recovery
description: "Audit an author's Google Scholar profile for missing publications, split citations, duplicate versions, and malformed [CITATION] records. Recover verified entries via Add articles and Merge only within authorized scope. Use for Google Scholar citation recovery, 谷歌学术吞引用、找回散落引用、补漏论文、合并重复版本. Not for checking a manuscript's bibliography."
---

# Google Scholar Citation Recovery

Recover legitimate attribution, not the largest possible number. Distinguish a missing **work**, a second **record of the same work**, and a missing **citation link**. Only the first two can normally be fixed on the profile.

## 1. Set scope and take a baseline

- Use the requested browser and signed-in profile. Match the stable profile ID, name and affiliation; check owner controls before edits. Do not confuse a coauthor, another signed-in account, or My Library with the target profile.
- Track **audit scope** and **edit scope** separately. "Check everything, add only these three" means audit the full profile and change only those works. A search, review, or "anything missing?" is read-only. Permission to merge versions of listed papers does not include adding other publications. Resolve shorthand against previously reviewed titles; ask if ambiguous.
- Record the current **All** citations, h-index, i10-index and visible article range. Expand the full profile for a whole-profile audit or before bulk edits. Capture title, displayed authors, venue, year, cited-by count, crossed-out counts and article links. Keep this baseline private and unchanged until the final comparison.

## 2. Search in both directions

For a full audit, use the [search playbook](references/search-playbook.md). Do not stop at arXiv IDs, titles already on the profile, or Scholar's first page.

1. **Work to records.** Search each work by title and a separate distinctive phrase. Try changed titles, author/venue combinations and identifiers. Check standalone results including `[CITATION]`, **All versions**, the profile detail's **Scholar articles**, and **Cited by**. A different search hit is not necessarily a missing version.
2. **Author to works.** Build an independent publication list from the author's homepage, CV, proceedings, author IDs and close collaborators. Cross-check Scholar's **Add articles** suggestions and author-name variants. Reconcile this list against the profile, including papers without arXiv IDs. Limit discovery only if the audit itself is scoped to named works.
3. **Citing papers to missed links.** For suspected gaps, verify citations in actual bibliographies and check whether the citing paper appears under a separate Scholar record. Other indexes supply leads, not counts to add.

Track each work as checked, pending, or blocked, plus any new candidates. If interrupted, resume at the first unresolved work after refreshing the profile. Respect rate limits; do not bulk scrape or bypass access controls.

## 3. Decide before changing anything

Verify **authorship** and **same-work identity** separately. Prefer a primary publication or verified preprint, supporting identifiers, coauthor overlap, title, venue/pages and version history. A surname, keyword, search rank or citation count alone is insufficient.

| Finding | Decision |
|---|---|
| Same work already attached to the profile entry | Skip; not a recovery. |
| Same work split across distinct records | Add only the unattached record if needed, then merge the verified versions. |
| Authored work entirely missing | Add only if covered by the user's request. Merge its own duplicate versions separately. |
| Distinct follow-up, wrong author, or uncertain identity | Keep separate. Explain uncertainty and ask only if it affects an action. |
| Real citation missing from the index | Report the citing source and gap. Do not add the citing paper as the user's work. |

## 4. Apply and verify

- Re-read the live profile and selection before each submission. In **Add articles**, select only the approved indexed records, not whole author groups. Do not create manual placeholders to manufacture citations. Verify the added rows before merging.
- Merge **one work at a time**. Check the selected titles and count, open **Merge**, inspect the choices again, and select the most accurate, linked publication as primary. Prefer a correct official entry over a malformed, higher-count citation stub. Confirm and verify one resulting row. Do not edit metadata, delete, unmerge, or change account settings without separate scope.
- If the page stalls or the result is uncertain, refresh and reconcile before retrying. Never resubmit blindly. If an add succeeded but its merge failed, pause, report the temporary duplicate, and resume from the merge, not the add. Do not delete it as a rollback. Pause on unexpected changes or an incorrect account.
- Compare the refreshed profile with the baseline. Verify affected rows, unrelated entries, and actual metric changes. Merged counts represent **distinct citing papers**; overlapping lists and already-counted duplicates make arithmetic sums unreliable. Flag any unexpected decrease or pending refresh instead of claiming success.

Report in the user's language: coverage, changes per work, verified before/after totals, unresolved leads and blockers. Distinguish the observed net change from an estimate. Say "no further matches in the checked sources," not "nothing is missing."
