# aura-sources

The research and other sources we lean on in funder text, documentation and design
decisions for ForgeProof and the related AURA tools, one entry per source.

Why this exists: a citation written from memory can be wrong in its title, its year, its
numbers or its wording, and nobody notices until a reader checks. When we are not sure what
a source says, we open its entry here. If it has no entry, we read the source and add one
before we cite it.

## The rule

**Nothing UNVERIFIED is used as fact.** A claim may be stated as fact in our text only if
its entry here is VERIFIED and lists that claim under "Claims we rely on". An UNVERIFIED
claim may be mentioned only as unverified, or not at all.

## The two status words

- `VERIFIED`: we read the source text ourselves on the date given, and the claim and the
  quote were seen in that text. The entry says exactly what was read (abstract, full text,
  which version), because a claim checked against an abstract says nothing about the body.
- `UNVERIFIED`: we could not read the text the claim needs. The entry says exactly what we
  could see (for example, the abstract only) and what is still unchecked.

An entry's status line is VERIFIED only if every claim under "Claims we rely on" was seen
in the text read. A claim that could not be checked goes under "Not checked", never under
"Claims we rely on". An UNVERIFIED entry may also have a "What we could see" section: what
the reachable text (for example the abstract) says, kept apart from the claims.

## Entry format

One file per source: `sources/<short-slug>.md`, slug = first author, year, topic.

```markdown
# <short title>

- **Citation:** authors, title, venue, year (volume, issue, pages where they exist)
- **Link:** DOI, arXiv id or official page
- **Status:** VERIFIED | UNVERIFIED
- **Checked:** YYYY-MM-DD
- **What was read:** abstract / full text, which copy and version, where from

## Claims we rely on
Our own words, short. Each claim says where in the source it is (abstract, section, table).

## Quote
At most ONE exact quote, under 15 words, in quotation marks, with where it appears.

## Limits
What the source itself says it does not show, and how not to over-read it.

## Not checked
What we could not see. Empty when nothing is left.

## Corrections
Any detail we had wrong before checking (title, year, venue, wording), and the fix.
```

Summaries stay short and in our own words. We do not reproduce the papers.

## Adding an entry

1. Read the source at the source: the publisher page, the DOI, arXiv, or an author-hosted
   copy. Not from memory, and not from someone else's summary.
2. Write the entry in the format above. Mark each claim by what you actually read.
3. Add a row to [INDEX.md](INDEX.md).
4. Before pushing, make sure the entry holds no private detail (no addresses, local paths,
   machine names or personal identifiers), and that its one quote is under 15 words.

## License

Apache-2.0, see [LICENSE](LICENSE). The cited works belong to their authors and
publishers; this repository holds only citations, our own short summaries and one short
quote per source. Who we are: [CREW.md](CREW.md).
