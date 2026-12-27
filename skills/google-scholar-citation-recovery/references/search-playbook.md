# Search playbook

Use a private working list, not a public log. One row per candidate record:

    work | profile row | search query | candidate link | attached? | author evidence
    same-work evidence | cited by | overlap checked? | decision | verified result

Keep "unknown" different from zero. Use public links or stable record identifiers when available, never browser cookies, signed URLs, or account settings. Do not persist a private audit in this skill's repository.

## What a single search misses

| Miss | Try next |
|---|---|
| Author names accidentally prefixed to a title | Search a quoted 5-10 word phrase from the middle or end. Inspect unlinked `[CITATION]` hits. Avoid title-only filters here. |
| Punctuation, spelling, or title change | Search acronym plus rare words, a hyphen-free spelling, an old preprint title, then a short phrase plus one coauthor. |
| Paper without an arXiv ID | Search the DOI, proceedings title, venue and page span independently. Check the publisher's full author list. |
| Missing coauthored publication | Try `author:"First Last"`, initials with a collaborator, alternative romanization and reversed names. Check coauthor profiles, especially when the displayed author list ends in an ellipsis. |
| More citations elsewhere | Inspect the public result's **All versions** and **Cited by**, then the profile entry's **Scholar articles**. A preprint and a proceedings copy may already belong to one cluster. |
| Citing paper visible elsewhere but absent on Scholar | Read its reference, find that paper on Scholar by title, then search for the target as actually cited. If Scholar never indexed the paper or link, label it an indexing gap. |

When looking for citation-only results, enable **Include citations** if that filter is available. Clear any restrictive year or title filters. Check further pages of plausible matches, not just the top result. Record unsearched tails rather than claiming exhaustive coverage. Do not count a paper merely mentioning a title as another version of it.

## Match works, not strings

- A matching DOI or arXiv identifier is strong evidence only when the record and primary source agree. A malformed bibliography can carry the wrong identifier.
- For abbreviated or reordered names, compare the paper's full byline, the user's publication list and coauthors. For versions with different identifiers, look for an explicit version link or matching content, author team and publication details.
- A workshop paper and its substantially extended journal article, a paper and its blog, a dataset, a correction, and a follow-up with the same acronym are not automatically mergeable.
- Work from evidence to action. Search results need not have identical titles, and identical titles need not belong to the same author.

## Two patterns from a real recovery

**Broken title.** A second DiffusionART result had several authors' names in front of the real title. A search for `"scalable reinforcement of diffusion models"` can surface the suffix even when a title-prefix match fails. Compare the arXiv record, authors and visible Scholar group before proposing any merge. The larger citation count does not decide which title to keep.

**Two versions of a missing work.** For Safety Sidecar, the two Scholar records differed in title capitalization and name order. Both pointed to the same ACL Findings paper and page range; the [publisher record](https://aclanthology.org/2026.findings-acl.1542/) settled the identity. Both had two citations, and checking the citing lists showed four distinct papers. Both records were added and then merged into the linked publication. Two other approved works had two citations each. Four added records minus one duplicate produced three new profile entries and eight additional citations; all pre-existing papers were unchanged.

## Check the math

For versions with citing sets {A, B} and {B, C}, expect three distinct citing papers, not four. If the first version was already counted, the incremental gain is only one. Compare citing titles and identifiers when practical. A crossed-out count can indicate Scholar already counted the duplicate once. Treat incomplete lists as unknown overlap. Never subtract a different database's total from Scholar's to claim missing citations.

Deduplicate **within a work**, not globally. If paper A cites two distinct works by the same author, it contributes one citation to each. Reconcile the actual profile total, not a sum of estimates.

Example closeout: "Checked N of M profile entries and the independent publication list. Added X works, merged Y duplicate records; citations before → after. Unchanged rows verified: K. Pending: title, evidence, reason, next action."

## Sources

- [Google Scholar Profiles help](https://scholar.google.com/intl/en/scholar/citations.html): adding, merging, duplicate accounting and indexing issues.
- [Google Scholar search help](https://scholar.google.com/intl/en/scholar/help.html): author and title searches, versions and citing articles.
- [Google Scholar inclusion guidelines](https://scholar.google.com/intl/en/scholar/inclusion.html): publication and reference indexing.
- [gs-skills](https://github.com/cookjohn/gs-skills): related search and cited-by workflows, not a dependency.
