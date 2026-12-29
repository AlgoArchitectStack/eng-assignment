# Engineering Workspace Assignment (`eng-assignment`)

## Environment Setup & Reproduction
1. Install Anaconda (Python 3.11.18) and VS Code.
2. Create and activate the isolated environment:
   ```bash
   conda create -n eng-ws python=3.11 -y
   conda activate eng-ws
   ```
3. Install dependencies and register Jupyter kernel:
   ```bash
   conda install numpy pandas matplotlib ipykernel -y
   python -m ipykernel install --user --name eng-ws --display-name "Python (eng-ws)"
   ```
## Impact of AI Across Software Development Stages
- **Planning & Requirements:** Accelerates drafting acceptance criteria, edge cases, and task breakdowns; requires human scoping to avoid over-engineering.
- **Architecture & Design:** Useful for comparing patterns and trade-offs quickly, though system boundaries and security constraints still need manual review.
- **Implementation:** Speeds up boilerplate, CLI commands, and UI scaffolding; developers must verify logic, types, and dependency compatibility.
- **Testing & QA:** Helps generate unit tests, fixtures, and reproduction steps, while real integration and regression suites remain essential.
- **Code Review & Security:** Flags common anti-patterns and readability issues early, but cannot replace contextual business-logic and vulnerability audits.
- **Deployment & Operations:** Aids CI/CD YAML authoring and log triage; rollbacks and production permissions require strict human sign-off.
- **Maintenance & Documentation:** Keeps READMEs, docstrings, and onboarding guides up to date as code evolves, provided docs are validated against actual commands.
