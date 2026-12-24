# Just et al. 2014: are mutants a valid substitute for real faults?

- **Citation:** René Just, Darioush Jalali, Laura Inozemtseva, Michael D. Ernst, Reid
  Holmes, Gordon Fraser, "Are mutants a valid substitute for real faults in software
  testing?", Proceedings of the 22nd ACM SIGSOFT International Symposium on Foundations of
  Software Engineering (FSE 2014), Hong Kong, pp. 654–665, November 2014.
- **Link:** https://doi.org/10.1145/2635868.2635929
- **Status:** VERIFIED
- **Checked:** 2026-12-24
- **What was read:** the full text (12 pages), from the first author's hosted PDF at
  homes.cs.washington.edu/~rjust/publ/mutants_real_faults_fse_2014.pdf. The ACM page refused
  automated access; authors, venue and pages were checked against the DOI record (Crossref).

## Claims we rely on

- Across 357 real faults in 5 open-source Java programs (about 321,000 lines of code), a
  test suite's mutant detection was correlated with its real-fault detection, and the
  correlation was statistically significant even when code coverage was controlled for.
  (Abstract.)
- That correlation was stronger than the correlation between statement coverage and
  real-fault detection. (Contributions list, §1.)
- 73% of the real faults were coupled to mutants made by commonly used mutation operators.
  (§1 and §3.1.)
- The study used about 230,000 mutants and both developer-written and automatically
  generated test suites. (§1, abstract.)

## Quote

"a statistically significant correlation between mutant detection and real fault
detection" (Just et al. 2014, abstract)

## Limits

These are the paper's own reported limits:

- For 95 of the 357 real faults (27%), the tests that expose the fault detected no
  additional mutants. (§3.2.)
- Of those 95, the authors judged 25 to need a stronger version of an existing mutation
  operator and 7 a missing operator (together reported as 10% of real faults), and 63 to
  have no obvious mutation operator at all, reported as 17% of real faults: an inherent
  limit of mutation analysis. (§1, Table 4.)
- For faults of that last kind, results from mutation analysis do not generalize. (§3.2.)
- The subjects are five Java projects (Chart, Closure, Math, Time, Lang), and the authors
  note that other programs might behave differently. (§3.4.)

Our own note, not the paper's: it does not study Python or AI-written code, which is what
ForgeProof checks. Do not carry its numbers over to that setting as measured.

## Not checked

Nothing that we rely on above. We did not check the per-project correlation coefficients.

## Corrections

None: the citation (FSE 2014) was right. Full proceedings name and pages added.
