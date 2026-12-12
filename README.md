# Cybercrime Agentic AI — Interactive Research Prototype

Prototype UI for **Agentic AI for Cybercrime Case Screening and Attack Pattern Analysis** (DIM 716). The landing page is **Module 4: Safety & Evaluation Lab**. The project includes related interactive guides for Module 2 and Module 3.

## 🌐 Live demo

After enabling GitHub Pages, the project will be available at:

`https://YOUR_USERNAME.github.io/cybercrime-agentic-ai-prototype/`

Replace `YOUR_USERNAME` with your GitHub username and use the actual repository name if different. This is a **URL pattern**, not a deployed link yet.

## Pages

| File | Content |
|---|---|
| `index.html` | Module 4 · Ethics, safety tests, synthetic ablation comparisons and human review |
| `module2.html` | Module 2 · Memory architecture and case walkthrough |
| `module3.html` | Module 3 · Rule-based multi-agent simulation with human review |
| `ETHICS_CASE_STUDY_TH.md` | Ethical case study / governance notes |
| `EVALUATION_PROTOCOL_TH.md` | Evaluation protocol and proposed metrics |
| `SEMINAR_SCRIPT_TH.md` | Seminar demo script |
| `TEST_CASES.json` | Synthetic safety fixtures |
| `assets/` | Preview images |
| `.nojekyll` | Disables Jekyll processing |

## Deploy to GitHub Pages (no Node.js, npm, Python or database needed)

1. Create a **Public** repository on GitHub named `cybercrime-agentic-ai-prototype` (or another name).
2. Upload **the contents of this folder**, not the parent ZIP or an extra nested directory. `index.html` must be directly in the repository root.
3. In the repository open **Settings → Pages**.
4. Under **Build and deployment**, set **Source = Deploy from a branch**.
5. Set **Branch = main**, **Folder = /(root)**, then click **Save**.
6. After GitHub reports deployment complete, open the URL shown under **Settings → Pages**.

GitHub Pages official documentation:
https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## Local check

Open `index.html` in a browser or run `python -m http.server 8000` from this folder, then navigate to `http://localhost:8000`.

## Limitations and ethics

- **Static web prototype**: runs wholly in the browser. It does not call a live LLM, retrieve online cases, or use a database.
- All demo case IDs/test records are **synthetic**. The safety checks are rule-based demonstrations.
- The displayed ablation scores are **illustrative outcomes of fixed synthetic fixtures**, not scientifically validated accuracy, safety gain, or model benchmarks.
- Review actions and audit exports in this prototype run in the browser; they are not stored in a secure server-side audit store. Anyone can simulate the reviewer role in this UI.
- No private victim information, API keys, personal identifying records, or sensitive evidence should be committed to the repository or deployed on Pages.
- Links to publications/NIST/OWASP are external research references only.

## Research title

**Agentic AI for Cybercrime Case Screening and Attack Pattern Analysis**

The prototype may be expanded later, but this repository is provided as a UI proof of concept for academic presentation, not a deployed cybercrime detection service.
