# Contributing to Job Application Agent

Thank you for your interest in contributing to **Job Application Agent**! Whether you are fixing a bug, improving documentation, optimizing agent performance, or proposing new features, your contributions are welcome.

Please read this guide to understand our contribution process, workflow, and quality standards.

---

## Code of Conduct

By participating in this project, you agree to abide by our [Code of Conduct](CODE_OF_CONDUCT.md). Please treat all contributors and maintainers with respect.

---

## Contribution Workflow Overview

We follow a standard GitHub fork-and-branch workflow:

```text
main (upstream) ──► Fork ──► Feature Branch ──► Focused Changes ──► Local Testing ──► Pull Request ──► Code Review ──► Merge
```

---

## Step-by-Step Contribution Guide

### 1. Fork the Repository
Click the **Fork** button at the top-right corner of the [repository page](https://github.com/kavyagada20/Job-Application-Agent) to create your personal copy on GitHub.

### 2. Clone Your Fork
Clone your fork to your local machine:

```bash
git clone https://github.com/<your-username>/Job-Application-Agent.git
cd Job-Application-Agent
```

Configure the original repository as the `upstream` remote to keep your fork updated:

```bash
git remote add upstream https://github.com/kavyagada20/Job-Application-Agent.git
git fetch upstream
```

### 3. Create a Feature Branch
Always create a new, descriptive branch from `main` before starting work. Do not work directly on `main`:

```bash
git checkout -b fix/issue-description
# or for a feature:
git checkout -b feature/feature-name
```

Branch naming conventions:
- `fix/<short-description>`: Bug fixes
- `feature/<short-description>`: New features or capabilities
- `docs/<short-description>`: Documentation additions or corrections
- `refactor/<short-description>`: Code cleanup without behavior changes
- `test/<short-description>`: Adding or updating tests

### 4. Set Up Your Local Environment

#### Create and Activate a Virtual Environment
We recommend Python 3.10+ (tested through Python 3.13):

**On Windows (Command Prompt / PowerShell):**
```bash
python -m venv venv
venv\Scripts\activate
```

**On macOS / Linux:**
```bash
python3 -m venv venv
source venv/bin/activate
```

#### Install Dependencies
```bash
pip install --upgrade pip
pip install -r requirements.txt
```

### 5. Configure Environment Variables Safely

> [!IMPORTANT]
> **Never commit your `.env` file, API keys, or personal candidate documents to Git.**
> The `.env` file is ignored by `.gitignore` to protect sensitive credentials.

Create a local `.env` file in the project root:

```env
GROQ_API_KEY=your_groq_api_key_here
TAVILY_API_KEY=your_tavily_api_key_here
GROQ_MODEL=qwen/qwen3.8-27b
```

You can obtain API keys from:
- [Groq Console](https://console.groq.com/keys)
- [Tavily AI Search](https://app.tavily.com/)

### 6. Run the Application and Validate Locally

#### Run the Web Application (Flask Dashboard)
```bash
python web.py
```
Open your browser and navigate to `http://localhost:5000`.

#### Run the CLI Orchestrator
```bash
python main.py sample_resume.txt "Deloitte Data Science role requiring Python, ML, and NLP"
```

#### Run Automated Tests
If you add or modify code, verify that all checks run cleanly:
```bash
pytest
```

### 7. Make Focused Changes
- Keep changes concise, modular, and focused on the assigned issue.
- Avoid large, unrelated refactoring in a bug fix PR.
- Preserve existing comments and docstrings unless directly updating them.
- Use synthetic, anonymized test fixtures for tests. **Do not use real resumes containing personally identifiable information (PII).**

### 8. Commit and Push Changes

Check your changes before committing:
```bash
git status
git diff
```

Ensure no unwanted files (e.g., `.env`, temporary files, `.DS_Store`) are staged:
```bash
git add <specific-files>
git commit -m "fix(parser): resolve text sanitization character corruption"
```

Follow clear, conventional commit messages:
- `fix: ...`
- `feat: ...`
- `docs: ...`
- `refactor: ...`
- `test: ...`

Push your feature branch to your fork:
```bash
git push -u origin fix/issue-description
```

### 9. Open a Pull Request

1. Navigate to your fork on GitHub.
2. Click **Compare & pull request**.
3. Ensure the base repository is `kavyagada20/Job-Application-Agent` and the base branch is `main`.
4. Fill out the pull request template completely:
   - Provide a concise description of the changes.
   - Reference the issue number (e.g., `Closes #11` or `Fixes #42`).
   - Describe manual or automated testing performed.
   - Check all items in the Contributor Checklist.
5. Submit the pull request.

### 10. Maintainer Review & Feedback
- A maintainer will review your pull request for code quality, architectural consistency, and security.
- Be responsive to feedback and constructive comments.
- If changes are requested, commit and push them to your existing feature branch. The pull request will update automatically:
  ```bash
  # Make updates locally
  git add <updated-files>
  git commit -m "address maintainer review comments"
  git push origin fix/issue-description
  ```
- Once approved, a maintainer will merge your PR.

---

## Security & Privacy Guidelines

- **Zero Tolerance for Exposed Secrets:** Do not commit API tokens, passwords, or cloud credentials.
- **Data Privacy:** Do not commit or submit real personal resumes, phone numbers, email addresses, or applicant identities. Use synthetic or anonymized sample data.
- **Reporting Security Issues:** If you discover a security vulnerability, please report it privately to the maintainers rather than creating a public issue.

