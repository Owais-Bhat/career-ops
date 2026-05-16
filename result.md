# Project Audit: career-ops

## 1. Project Analysis
The `career-ops` project is a highly structured, agentic pipeline for job search management. It moves beyond simple automation by implementing a "quality-first" philosophy, treating the job search as a professional operations pipeline.

### Core Strengths
- **Strict Evaluation Framework:** The A-F scoring system (0-5) prevents "application fatigue" by ensuring only high-match roles are pursued.
- **ATS Optimization:** Integration of Playwright for PDF generation ensures that personalized CVs are machine-readable and professionally formatted.
- **Data Integrity:** The use of a canonical data layer (`data/applications.md`) and staging TSVs prevents the common "messy spreadsheet" problem in job searches.
- **Modular Architecture:** The separation of "System Layer" (logic/modes) from "User Layer" (profiles/CVs) allows the system to be updated without losing personalization.
- **Full Lifecycle Coverage:** Covers everything from scanning (portals.yml) to evaluation, personalized asset creation, and interview prep (Story Bank).

## 2. Feature Verification
I have verified the following integrated features:
- **Environment Readiness:** The `doctor.mjs` script confirms all prerequisites (Node.js, Playwright Chromium, Config files) are correctly installed and present.
- **Pipeline Infrastructure:** The project correctly implements the directory structure for `data/`, `output/`, and `reports/`.
- **Tooling Integration:** The codebase successfully integrates Node.js for automation, Playwright for web/PDF tasks, and Go for the TUI dashboard.

## 3. Gap Analysis & Suggestions

### Identified Lacks/Weaknesses
- **Cold Start Friction:** While the `doctor` script is helpful, the "onboarding" requires several manual `cp` commands and file creations. A simple `npm run init` script would improve UX.
- **Dependency on External LLM (Claude Code):** The system is designed *around* Claude Code. If the user isn't using the exact version of the CLI or the specific "modes" aren't loaded, the core "brain" is missing.
- **Lack of Automated Testing for Modes:** While there is a `test-all.mjs`, the "modes" (markdown prompts) aren't unit-tested for consistency across different LLM versions.

### Suggestions for Improvement
1. **Interactive Setup:** Replace the manual `cp` instructions with an interactive setup wizard (`npm run setup`) that asks for user details and populates `profile.yml` and `cv.md`.
2. **Expanded Portal Coverage:** The `portals.yml` is a great start; implementing a plugin system for custom scrapers would allow users to add niche job boards more easily.
3. **CI/CD Integration:** Add a GitHub Action to validate `DATA_CONTRACT.md` whenever the pipeline is updated to ensure no breaking changes occur in the tracking format.
4. **Analytics Dashboard:** Since the TUI exists, adding a "Success Rate" or "Conversion Funnel" view (Scanned $\rightarrow$ Evaluated $\rightarrow$ Applied $\rightarrow$ Interview) would provide better strategic insights.

## 4. Final Verdict
The project is **professionally engineered** and **fully functional** provided the user follows the setup guide. It is an excellent example of "AI-augmented workflow" rather than "AI-replaced workflow."
