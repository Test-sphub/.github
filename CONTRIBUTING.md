# Contributing to the Tech Hubs

Welcome! Whether you are building an AI model, a mobile app, or writing robotics firmware, we are excited to have you. 

To keep our codebase stable and ensure your code gets reviewed efficiently, all interns and staff must strictly adhere to the following workflow.

## 1. The Golden Rule
**You cannot push code directly to the `main` branch.** The `main` branch is the single source of truth and must always contain working, deployable code. All changes must be made on a dedicated branch and submitted via a Pull Request (PR).

## 2. Branch Naming Conventions
Before you run `git checkout -b`, ensure your branch name follows our exact format. If your branch is incorrectly named, your PR will be rejected.

* **`feature/[description]`**: For all new capabilities or routine maintenance. 
  * *Example: `feature/bluetooth-pairing` or `feature/update-react-native`*
* **`bugfix/[description]`**: For fixing non-urgent errors in the code.
  * *Example: `bugfix/login-crash`*
* **`hotfix/[description]`**: **(Staff/Seniors Only)** For critical, time-sensitive fixes on production systems.
  * *Example: `hotfix/database-connection-failure`*
* **`release/[version]`**: **(Lecturers Only)** For staging code before hardware/app store deployment.
  * *Example: `release/v1.2.0`*

## 3. The Development Workflow
1. **Sync up:** Always start by pulling the latest `main` branch (`git pull origin main`).
2. **Branch out:** Create your correctly named branch.
3. **Commit often:** Write clear, concise commit messages. Do not bundle massive, unrelated changes into a single commit.
4. **Test locally:** Ensure your code runs on your machine or simulator before pushing.
5. **Open a PR:** Push your branch to GitHub and open a Pull Request against `main`.

## 4. Pull Request Requirements
Your code will not be merged unless it meets these criteria:
* **Description:** You have clearly explained *what* you changed and *why*.
* **Passing Tests:** The automated CI/CD checks (like build tests or linters) show a green checkmark.
* **Peer Review:** You have received at least one approval from a peer or your hub's lecturer.

Once merged, **your branch will be automatically deleted** to keep the repository clean.
