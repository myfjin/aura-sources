# Offutt 1992: the coupling effect

- **Citation:** A. Jefferson Offutt, "Investigations of the software testing coupling
  effect", ACM Transactions on Software Engineering and Methodology (TOSEM), vol. 1, no. 1,
  pp. 5–20, January 1992.
- **Link:** https://doi.org/10.1145/125489.125473
- **Status:** UNVERIFIED
- **Checked:** 2026-12-24
- **What was read:** the abstract and bibliographic record only, as deposited with the DOI
  registry (Crossref) and mirrored by OpenAlex. The full text could not be reached: the ACM
  Digital Library refused automated access (HTTP 403), and the author-site and CiteSeerX
  copies we tried did not return the paper.

## Claims we rely on

None yet. The claim we wanted to rely on could not be checked (see "Not checked").

## What we could see (abstract only)

Seen in the abstract, and only as strong as an abstract:

- The paper tests the *coupling effect*: the hypothesis that test data which detect simple
  faults are sensitive enough to also detect more complex faults. (Abstract.)
- The abstract reports that all of its results support the coupling effect, for the class
  of faults it studied, and concludes that testing for simple faults also tests for more
  complex ones implicitly. (Abstract.)

## Quote

"explicitly testing for simple faults, we are also implicitly testing for more complicated
faults" (Offutt 1992, abstract)

## Limits

- The abstract says the investigation covers one particular class of software faults.
  Which class, on which programs, is not in the abstract.
- An abstract-level statement is not a measured rate. Do not write *most* or a percentage
  from this entry.

## Not checked

- The claim we wanted to rely on: that tests which kill all simple (first-order) mutants
  also kill most complex (higher-order) mutants. The abstract does not give a rate, and we
  could not read the results section.
- Any numbers: how many higher-order mutants were generated, what share were killed.
- The programs and the fault class studied.

## Corrections

None: the citation (TOSEM, 1992) matched the DOI record. Volume, issue and pages added.
