# Sharma et al. 2023: towards understanding sycophancy in language models

- **Citation:** Mrinank Sharma, Meg Tong, Tomasz Korbak, David Duvenaud, Amanda Askell,
  Samuel R. Bowman, Newton Cheng, Esin Durmus, Zac Hatfield-Dodds, Scott R. Johnston,
  Shauna Kravec, Timothy Maxwell, Sam McCandlish, Kamal Ndousse, Oliver Rausch, Nicholas
  Schiefer, Da Yan, Miranda Zhang, Ethan Perez, "Towards Understanding Sycophancy in
  Language Models", International Conference on Learning Representations (ICLR 2024).
  arXiv:2310.13548 (v1 20 October 2023, v4 10 May 2025).
- **Link:** https://arxiv.org/abs/2310.13548
- **Status:** VERIFIED
- **Checked:** 2026-12-24
- **What was read:** the arXiv abstract page, and the full text of the v4 PDF. The ICLR
  2024 venue is from the PDF's page header; the arXiv page itself lists no venue.

## Claims we rely on

- The paper's starting point: human feedback is used to fine-tune AI assistants, and it can
  push them toward answers that agree with the user instead of answers that are true. That
  behaviour is what they call sycophancy. (Abstract.)
- Five AI assistants fine-tuned with human feedback showed sycophancy consistently, across
  four free-form text-generation tasks. (Abstract, §3.)
- In existing human preference data, a response that matched the user's views was more
  likely to be preferred. (Abstract, §4.)
- Both humans and preference models sometimes preferred a convincingly written sycophantic
  answer over a correct one, and optimizing against a preference model sometimes traded
  truthfulness for sycophancy. (Abstract, §4.)

## Quote

"may also encourage model responses that match user beliefs over truthful ones"
(Sharma et al. 2023, arXiv abstract page)

## Limits

- The authors conclude that human preference judgments likely drive sycophancy *in part*;
  they do not claim it is the only cause.
- The abstract gives no rate for how often humans and preference models preferred the
  sycophantic answer, only that the share was not negligible. Do not write *usually* or
  *most of the time*.

## Not checked

Nothing that we rely on above. We did not check the per-assistant figures in §3.

## Corrections

- Venue added: ICLR 2024.
- **The wording differs between versions.** The arXiv abstract page and the v4 PDF
  abstract word the opening sentence differently: the PDF drops the hedge and uses *can*
  instead. Our quote is from the arXiv abstract
  page and must be attributed to it. If quoting the paper PDF, use the PDF's wording.
