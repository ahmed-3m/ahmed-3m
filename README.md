<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/hero-light.svg">
  <img src="assets/hero-light.svg" alt="Ahmed Mohammed, AI/ML Engineer, Linz, Austria. M.Sc. AI, JKU Linz." width="100%">
</picture>

I build computer vision systems to inspect manufactured products and recognize unfamiliar images, and AI assistants for planning and customer support. M.Sc. AI from JKU Linz (thesis graded 1 under Prof. Sepp Hochreiter), based in Linz, Austria, available full time now (eligible for Austria's Rot-Weiß-Rot Karte für Studienabsolventen — no labour-market test).

[Portfolio](https://ahmed-3m.github.io/) ([DE](https://ahmed-3m.github.io/?lang=de)) · [CV (PDF)](https://ahmed-3m.github.io/cv.pdf) · [Email](mailto:ahmed.mo.0595@gmail.com) · [Book a call](https://calendly.com/ahmed-3m) · [LinkedIn](https://www.linkedin.com/in/ahmed-3m/) · [Hugging Face](https://huggingface.co/ahmed-3m) · [W&B](https://wandb.ai/ahmed-mu-0593) · [Thesis PDF](https://ahmed-3m.github.io/Mohammed_Ahmed_Thesis_Diffusion_OOD_Detection.pdf) · [JKU Record](https://epub.jku.at/obvulihs/content/titleinfo/14374221) · [ORCID](https://orcid.org/0009-0004-8934-1270) · [AI News](https://ahmed-3m.github.io/news/)

## What I do

- **Applied machine learning & computer vision.** Python, PyTorch, Lightning, Diffusers, YOLOv8m and Weights & Biases, from experiment design to results that hold up across seeds.
- **LLM products.** Multi-provider routing, `pgvector` memory, scheduled jobs and deterministic scheduling behind an assistant in invitation-only beta.
- **Agent tooling.** Deterministic checks and workflows for AI coding agents. I build with Claude Code and Copilot openly, and my TypeScript and web work is AI-assisted.

## Selected work

| Project | What it is |
|---|---|
| [**InkjetOOD**](https://github.com/ahmed-3m/InkjetOOD) | PROFACTOR Zer0P contract (continued at JKU): annotated print images in Roboflow and built a YOLO-only inspection system, then built a two-stage YOLOv8m + conditional diffusion thesis pipeline establishing a 0.8673 ± 0.0230 AUROC baseline under 5-fold CV on `FTI_Zer0P` (separation loss showed no statistically significant gain after Holm correction). [See both approaches](https://ahmed-3m.github.io/case-studies/inkjet-ood/) · [Weights](https://huggingface.co/ahmed-3m/InkjetOOD) |
| [**DiffusionOOD**](https://github.com/ahmed-3m/DiffusionOOD) | M.Sc. thesis code (graded 1). A conditional diffusion model with class-conditional separation loss reaches 99.03% ± 0.07% AUROC on CIFAR-10 airplane-vs-rest (binary, single ID class, 3-seed mean; +6.5 pp over 92.52% ± 11.07% baseline; not comparable to multi-class CIFAR-10 OOD leaderboards). [Case study](https://ahmed-3m.github.io/case-studies/diffusion-ood/) · [Weights](https://huggingface.co/ahmed-3m/DiffusionOOD) |
| [**mergeproof**](https://github.com/ahmed-3m/mergeproof) | Zero-dependency, LLM-free merge gate for AI-agent pull requests (`MERGE`, `RETRY`, `HUMAN`) with `0` LLM calls, so the agent being judged cannot talk its way past the gate. Passing deterministic checks does not guarantee defect-free code. [npm](https://www.npmjs.com/package/@ahmed-3m/mergeproof) · [Illustrative playground](https://ahmed-3m.github.io/?view=full#mergeproof-playground) |
| [**Sihem**](https://ahmed-3m.github.io/case-studies/sihem/) | Independent side project (tech2b incubator, Linz): habits and daily-routines assistant in invitation-only beta on Telegram and PWA (with a native Kotlin/Jetpack Compose Android client in private testing), built around a deterministic `generators → arbiter → composer` loop and `pgvector` memory. Code is private during beta; public case study includes a 3-scenario walkthrough. |
| [**Elbostan Pazar bot**](https://github.com/ahmed-3m/Elbostan-Pazar-bot) | A Facebook Messenger bot grounded in store facts that answers a real shop's customers about prices, hours and delivery. |
| [**brainstorm2idea**](https://github.com/ahmed-3m/brainstorm2idea) and [**idea2prototype**](https://github.com/ahmed-3m/idea2prototype) | Zero-dependency tools that take a fuzzy idea to a linted brief, then to a tested prototype, with any coding agent. |

<sub>Open-source repositories above are maintained for reproducibility and direct use; Sihem stays private while in invitation-only beta.</sub>

<details>
<summary><strong>The thesis result in one chart</strong></summary>
<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/thesis-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/thesis-light.svg">
  <img src="assets/thesis-light.svg" alt="Separation loss raised mean AUROC on CIFAR-10 airplane-vs-rest (binary) from 92.52% to 99.03% and cut the spread between three seeds from 11.07 to 0.07." width="100%">
</picture>

Five external benchmarks score between 90.50% and 96.97% AUROC. The ROC curves below are drawn from the audited raw scores of seed 42, where the within-CIFAR AUROC is 98.98%.

<img src="assets/ood-roc.png" alt="ROC curves for CIFAR-10 out-of-distribution detection against six comparison sets, all well above the diagonal." width="100%">

[Thesis LaTeX source](https://github.com/ahmed-3m/thesis-diffusion-ood-latex)

</details>

## Latest work

<!-- latest-work:start -->
- Dec 4, 2026: Improve the Genie lamp contrast in cream mode ([ahmed-3m.github.io #362](https://github.com/ahmed-3m/ahmed-3m.github.io/pull/362))
- Dec 4, 2026: Give Genie a 3D orbit and a spinning lamp launcher ([ahmed-3m.github.io #358](https://github.com/ahmed-3m/ahmed-3m.github.io/pull/358))
- Dec 4, 2026: Replace Genie launcher orb with GenieMark and canvas opening animation ([ahmed-3m.github.io #359](https://github.com/ahmed-3m/ahmed-3m.github.io/pull/359))
- Dec 4, 2026: Add post on multilingual claim verification and zero-leak proxies ([ahmed-3m.github.io #361](https://github.com/ahmed-3m/ahmed-3m.github.io/pull/361))
- Dec 4, 2026: Fix wrapping and spacing in the EN/DE full-view hero ([ahmed-3m.github.io #357](https://github.com/ahmed-3m/ahmed-3m.github.io/pull/357))
<!-- latest-work:end -->

## Activity

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/activity-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/activity-light.svg">
  <img src="assets/activity-light.svg" alt="Bar chart of GitHub contributions per week over the last 12 months." width="100%">
</picture>

<!-- owner: ahmed-3m | last-reviewed: 2026-12-01 | review-on: role-change, major-release, new-paper, sihem-public-launch -->
