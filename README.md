# SE-LAB-EX-1: Kanban Task Manager

## Project Description

This project is a web-based application developed as part of the Software Engineering lab. The goal of the project is to implement a collaborative development workflow using Git and GitHub while building a functional frontend application. The app is a Kanban-style task manager built with React and Vite.

---

## Team Members

| Name                       | Student ID |
| :------------------------- | :--------- |
| Amirhossein Malekmohammadi | 401106577  |
| Mehrazin Malekghasemi      | 401100539  |

---

## Github Repository

Below are the steps taken to initialize and organize our collaborative environment:

### 1. Repository Creation

We initialized a public repository named `SE-LAB-EX-1` with a detailed description and an automated `.gitignore` file for environment hygiene.
![Repository Creation](images/new-repo.png)

### 2. Secure Authentication (SSH Setup)

To securely interact with the GitHub remote, we generated an Ed25519 SSH key pair and added the public key to our GitHub accounts.
![SSH Key Generation](<images/1%20(2).png>)
![Adding SSH Key to GitHub](images/2.png)
![SSH Key Verified](images/3.png)

### 3. Cloning the Repository

Once the repository was set up and authentication was configured, we cloned the repository to our local machines.
![Git Clone](images/2.5.png)

### 4. Team Collaboration

To enable concurrent development, team members were added as collaborators with direct write access.
![Invite Collaborator](images/invite-collaborator.png)

### 5. Project Management

We utilized GitHub Projects to create a Kanban-style board for tracking tasks from "Backlog" to "Done."
![Project Creation Settings](images/project-creation-settings.png)
![Project Overview](images/project-overview.png)
![Project Boards](images/project-boards.png)

**Repository Link:** https://github.com/MehrazinM/SE-LAB-EX-1
**Deployed App (Github Pages):** https://mehrazinm.github.io/SE-LAB-EX-1/

---

## Project Development Process

### Branch Structure

We used multiple meaningful branches to manage our development process:

- **main**: Production/stable branch (protected).
- **dev**: Development branch for integration.
- **feature**: Used for new functional features.
- **hotfix**: Used for urgent bug fixes.
- **setup/vite-react**: Initial project setup and component architecture.
- **gh-pages**: Automated deployment branch.

#### Branch Creation

Branches were created locally to isolate development work:
![Branch Creation Commands](images/4.newBranch1.png)

#### Remote and Local Branch Overview

![Branches Screenshot](images/git-branches.png)

---

### .gitignore Usage

We used a `.gitignore` file to ensure that unnecessary files like `node_modules`, build logs, and environment variables are not tracked.
Key ignored items:

- `node_modules/`
- `dist/`
- `.env`
- `npm-debug.log*`

---

## Commit Strategy

The project includes **over 30 meaningful commits**. Each commit represents a specific logical change in the project following the **Atomic Commit** principle.

| Hash      | Commit Message                              | Description                                 |
| :-------- | :------------------------------------------ | :------------------------------------------ |
| `e3b57c1` | chore: initialize Vite + React project      | Set up the base project structure.          |
| `5c46a16` | feat: add column component                  | Created the core UI for the Kanban columns. |
| `0af3a04` | feat: making changes stored at localStorage | Added persistence for task data.            |
| `73bef8c` | feature: add drag and drop of tasks         | Implemented core Kanban functionality.      |
| `eaeb28a` | frontend: style: correct bg color           | UI refinement for light/dark mode.          |

---

## Conflict Resolution

During development, we resolved at least **two merge conflicts** manually.

### Conflict 1: TaskCard Component Merge

- **Context**: While merging changes from a remote `feature` branch into our local `dev` branch, a conflict arose in the `frontend/src/TaskCard.jsx` file.
- **Cause**: Both the incoming change and the current version had modifications to the `TaskCard` component, including different state management for editing and styling adjustments.
- **Resolution**: We used the VS Code merge editor to compare and combine the changes. The "Accept Incoming Change" and "Accept Current Change" options were used to selectively integrate the desired code, ensuring all functionality and styling were preserved. The merge was then committed.
  ![TaskCard Conflict Merge](images/9.1conflict.png)
  ![TaskCard Conflict Resolution](images/9.2conflict.png)

### Conflict 2: Column Component Merge

- **Context**: Another conflict occurred in `frontend/src/Column.jsx`.
- **Cause**: This conflict involved the `handleMoveNote` function and associated component structure, with differences in how events and component re-renders were managed.
- **Resolution**: Similar to the previous conflict, the VS Code merge editor was used. We carefully reviewed the "Incoming Change" (likely from another branch or remote) against the "Current Change" in our working branch. The resolution involved selecting the correct logic for the `handleMoveNote` function and the surrounding JSX to ensure the drag-and-drop functionality remained robust. The merge was then committed.
  ![Column Conflict Merge](images/9.3.conflict.png)
- **Evidence**: See commit `f7d2181` (_merge: Resolve merge conflicts and return dev to a working commit_).

---

## Protected Branch

The **main branch is protected** to enforce code quality.
Rules applied:

- **Direct push disabled**: No code can be pushed directly to `main`.
- **Pull Request required**: All changes must go through a PR from `dev`.
- **Status checks**: Deployment workflows must pass before merging.

---

## Pull Request Workflow

To maintain code quality and protect the `main` branch, all completed changes were merged through Pull Requests rather than being pushed directly. After finishing and testing features in the `dev` branch, we opened a Pull Request to merge `dev` into `main`.

### 1. Opening the Pull Request

Once development on the `dev` branch was complete, GitHub detected the difference between `dev` and `main` and provided the **Compare & pull request** option. This allowed us to review the proposed changes before merging.
![Compare & Pull Request](images/pull_request.1.jpg)

### 2. Merging the Pull Request

After verifying the branch changes and ensuring the project was ready for release, we used the **Merge pull request** option to integrate the `dev` branch into `main`.
![Merge Pull Request](images/pull_request.2.jpg)

### 3. Merge Commit Confirmation

After the merge was completed, GitHub created a merge commit to record the integration of the Pull Request into the protected `main` branch.
![Merge Commit Message](images/pull_request.3.jpg)

---

## Continuous Deployment (GitHub Actions)

We implemented a CI/CD pipeline using GitHub Actions. Every push to the `main` branch triggers an automated build and deployment to GitHub Pages.

Key Workflow Commits:

- `60f1ce9`: add deploy workflow
- `8c18428`: update workflow with vite.dev/guide

---

## Lab Questions

### 1. What is the `.git` folder?

The `.git` folder is a hidden directory at the root of a project that acts as the repository's database. It stores all version control information, including commit history, branch pointers, configuration settings, and the object database.

- **Creation**: It is created using the `git init` command or automatically when running `git clone`.

### 2. Meaning of "Atomic" in Commits and Pull Requests?

- **Atomic Commit**: A commit that contains only one logical change (e.g., just adding a button, not fixing a bug AND adding a button). This makes it easier to roll back changes without losing unrelated work.
- **Atomic Pull Request**: A PR that focuses on a single feature or fix. It should be small enough to be easily reviewed but complete enough to be functional.

### 3. Differences: `fetch`, `pull`, `merge`, `rebase`, `cherry-pick`

- **fetch**: Downloads changes from the remote without merging them into your local code.
- **pull**: Combines `fetch` and `merge`. It downloads changes and immediately integrates them.
- **merge**: Combines the history of two branches by creating a "merge commit."
- **rebase**: Moves the entire history of a branch onto the tip of another, creating a linear history.
- **cherry-pick**: Applies the changes from a specific single commit from one branch to another.

### 4. Differences: `reset`, `revert`, `restore`, `switch`, `checkout`

- **reset**: Moves the branch pointer to a previous commit (can delete history).
- **revert**: Creates a _new_ commit that undoes the changes of a previous commit (safe for shared history).
- **restore**: Used to undo changes in the working directory or staging area for specific files.
- **switch**: A modern command specifically for changing branches.
- **checkout**: An older, multi-purpose command used to switch branches or restore files.

### 5. What is Stage (Index) and `stash`?

- **Stage (Index)**: A middle ground between the working directory and the repository. Files added here via `git add` are prepared for the next commit.
- **stash**: A command that "hides" or saves your uncommitted changes temporarily so you can switch branches without committing unfinished work. You can bring them back later using `git stash pop`.

### 6. Concept of Snapshot vs Commit

Git does not store "diffs" (changes between files) like older systems. Instead, it takes a **Snapshot** of what all your files look like at that moment. A **Commit** is the object that points to this snapshot, including metadata like the author, date, and parent commit.

### 7. Local vs Remote Repository

- **Local Repository**: Resides on your physical machine. You can commit, branch, and view history offline.
- **Remote Repository**: Hosted on a server (like GitHub). It serves as a central hub for the team to share their snapshots via `push` and `pull`.
