# CV review notes: December 2026

Base: copy of `February 2026/cv_7.tex`, not edited yet.

## 1. Out of date (most important)
- **Current position is missing.** The last entry is the B.Sc. (2021–2025). If you are now at Oxford Statistics (your account email suggests you are), add it at the top of Education with dates, supervisor(s) and funding/scholarship.
- **Contact details.** The phone number is Iranian (+98) and the email is Gmail. Consider a UK number (or none) and your university email. Swap Telegram for Google Scholar / ORCID.
- **Statuses from early 2026 that have since resolved:**
  - Gibbs sampling paper: "Under Review at UAI 2026". UAI 2026 has happened, so update to accepted / new venue / arXiv.
  - EPFL Parseval work: "Under review at ICML 2026". Same. If it was accepted, move it to Publications.
  - "Developing … Deep RL (Spring 2026)": change to past tense ("Designed course material for …").
  - "Reviewer at ICLR 2026": add later venues (NeurIPS 2026, ICLR 2027, …) if you reviewed for them.
- Add anything from 2026: new papers or preprints, talks, schools/workshops, scholarships, teaching at Oxford.

## 2. Accuracy / consistency
- ICLR 2025 paper title: arXiv 2411.08923 is, I believe, *"Aligning Visual Contrastive Learning Models via Preference Optimization"*, but the CV says "Optimizing Contrastive Learning models via …". Check and fix.
- SIAM paper: the year column says 2023 but the venue line says 2025. Pick one (the publication year). There is no link either; add a DOI.
- Author formats are mixed: full names for some papers, initials (R. Kazemi, B. Khodabandeh) for others. Use one style.
- Sajjad Amini's link is `sharif.edu/~s_amini/` in one place and `sharif.ir/~aamini/` (shown as "A. Amini") in the SIAM entry. Check this is the right person and URL.
- "IPHO" (Awards) vs "IPhO" (Education). Use IPhO.
- DinoV2 → DINOv2; Toefl-iBT → TOEFL iBT; Erdos-Renyi → `Erd\H{o}s--R\'enyi`; "Highschool" → high school.

## 3. Ordering
- Publications are not in order (2025, 2024, 2023, 2026). Use reverse chronological, or split into *Conference / Journal / Preprints & under review*.
- Awards are not in order either (2021, 2020, 2024, 2024).

## 4. Wording
- LORE: "Conceived and developed / designed / implemented / conducted" plus "*Co-first author. led optimization formulation and experiments." says the same thing twice and has a lowercase "led". Shorten to one line on the contribution and one on the result. Put the co-first-author marker as a footnote shared by all papers.
- ICLR entry: "*Co-first author; As a primary contributor." is redundant.
- SIAM entry: drop "Voluntary" in the link slot; it reads oddly.
- "Voluntary Teaching Experience" → **Teaching**. "Voluntary" undersells Head TA roles.
- Misc: "Part of a research group, as a mentor, coordinating meetings…" is vague. Name the group, or cut it.

## 5. Trimming (now that you are a grad student)
- **Relevant Coursework** and **Course Projects** take a lot of space for undergrad material. Keep at most the LoRA/RMT project (it is research-like) and maybe the information-geometry one. Drop GAN-BERT and the game-theory project.
- High-school math contests (WMTC/IMC/WMC) and Olympiad tutoring can go. IPhO silver and national gold stay.
- The TOEFL score is probably more than 2 years old (expired), and it is irrelevant once you are at a UK university. Consider dropping it.
- Research interests: there are 6 broad items. Narrow them to the 3–4 that match your current research.
- Optional: the Stanford PhD admission is commented out. Whether to include it as a distinction is your call.

## 6. LaTeX housekeeping
- `\usepackage{lipsum}` is unused. Remove it.
- There are a lot of commented-out old content. Fine to keep in the file, but it makes editing harder.
- The PDF is named `cv - borna.pdf` and was copied over from February. Rebuild after editing so the PDF is not stale.
