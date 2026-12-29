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
## Request Flow (Browser → API → Database → Browser)
<img width="450" height="600" alt="request_flow_diagram" src="https://github.com/user-attachments/assets/fe2d7ae4-4647-4eb6-bb84-ce9005059cb4" />

### Step-by-Step Trace
1. **Browser / Client:** When a user clicks a button or submits a form, the browser creates an HTTP request (`GET`, `POST`, etc.) with headers and any auth token.
2. **DNS & HTTPS/TLS:** DNS translates the domain name into the server's IP address, and TLS establishes a secure, encrypted HTTPS connection.
3. **API / Backend Server:** The request reaches the matching API route. The server verifies authentication, validates the input data, and executes the business logic.
4. **Database (MongoDB / SQL):** The backend runs a query to read or write the required data and receives the result.
5. **Response Packaging:** The API server formats the query result as JSON and attaches an appropriate HTTP status code (e.g., `200 OK`, `201 Created`, `400 Bad Request`).
6. **UI Update:** The browser receives the HTTP response, parses the JSON data, and updates the screen for the user.
