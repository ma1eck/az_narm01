# SE-LAB-EX-1: Kanban Task Manager

## Project Description
This project is a web-based application developed as part of the Software Engineering lab. The goal of the project is to implement a collaborative development workflow using Git and GitHub while building a functional frontend application. The app is a Kanban-style task manager built with React and Vite.

---

## Team Members
| Name | Student ID |
| :--- | :--- |
| Amirhossein Malekmohammadi | 401106577 |
| Mehrazin Malekghasemi | 401100539 |

---

## Github Repository

Below are the steps taken to initialize and organize our collaborative environment:

### 1. Repository Creation
We initialized a public repository named `SE-LAB-EX-1` with a detailed description and an automated `.gitignore` file for environment hygiene.
<p align="center">
  <img src="images/new-repo.png" width="800">
</p>

### 2. Secure Authentication (SSH Setup)
To securely interact with the GitHub remote, we generated an Ed25519 SSH key pair and added the public key to our GitHub accounts.

<p align="center">
  <img src="images/1.png" width="800">
</p>
<p align="center">
  <img src="images/2.png" width="800">
</p>
<!-- ![SSH Key Verified](3.png) -->
<p align="center">
  <img src="images/3.png" width="800">
</p>

### 3. Cloning the Repository
Once the repository was set up and authentication was configured, we cloned the repository to our local machines.
<!-- ![Git Clone](2.5.png) -->

<p align="center">
  <img src="images/2.5.png" width="800">
</p>

### 4. Team Collaboration
To enable concurrent development, team members were added as collaborators with direct write access.
<!-- ![Invite Collaborator](invite-collaborator.png) -->

<p align="center">
  <img src="images/invite-collaborator.png" width="800">
</p>
### 5. Project Management
We utilized GitHub Projects to create a Kanban-style board for tracking tasks from "Backlog" to "Done."
![Project Creation Settings](project-creation-settings.png)
![Project Overview](project-overview.png)
![Project Boards](project-boards.png)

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
<!-- ![Branch Creation Commands](4.newBranch1.png) -->
<p align="center">
  <img src="images/4.newBranch1.png" width="800">
</p>

#### Remote and Local Branch Overview
<!-- ![Branches Screenshot](git-branches.png) -->
<p align="center">
  <img src="images/git-branches.png" width="800">
</p>

#### Branch Protection
<!-- ![Branches Protections](branch-protection.png) -->
<p align="center">
  <img src="images/branch-protection.png" width="800">
</p>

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

| Hash | Commit Message | Description |
| :--- | :--- | :--- |
| `e3b57c1` | chore: initialize Vite + React project | Set up the base project structure. |
| `5c46a16` | feat: add column component | Created the core UI for the Kanban columns. |
| `0af3a04` | feat: making changes stored at localStorage | Added persistence for task data. |
| `73bef8c` | feature: add drag and drop of tasks | Implemented core Kanban functionality. |
| `eaeb28a` | frontend: style: correct bg color | UI refinement for light/dark mode. |

---

## Conflict Resolution

During development we encountered multiple merge conflicts while integrating branches. These conflicts happened because different branches modified the same sections of code or project files. We resolved them manually using Git and the VS Code Merge Editor.

---

### Conflict 1: Component Code Conflicts

#### 1. Column.jsx Conflict

- **File:** `frontend/src/Column.jsx`
- **Cause:** Both branches modified the column deletion logic and button behavior. One version introduced a `confirmDeleteCol` handler and additional button attributes, while the other version had a different structure for the delete button.

- **Resolution Process:**
  1. Git reported the conflict when attempting to merge branches.
  2. VS Code displayed the conflict markers and opened the **Merge Editor**.
  3. We reviewed **Current Change** and **Incoming Change**.
  4. We combined the correct event handler (`confirmDeleteCol`) with the appropriate JSX structure.
  5. After verifying the functionality, we staged the resolved file and committed the merge.

<p align="center">
  <img src="images/9.3.conflict.png" width="800">
</p>

---

#### 2. TaskCard.jsx Conflict

- **File:** `frontend/src/TaskCard.jsx`
- **Cause:** Both branches introduced changes to the task editing logic. The incoming version added `useState` hooks for editing tasks (`isEditing`, `editedTask`), while the current version already contained fields such as `title`, `description`, and `due_date`.

- **Resolution Process:**
  1. The merge produced conflict markers inside the component.
  2. Using the **VS Code Merge Editor**, we inspected both implementations.
  3. We kept the new state-management logic for editing while preserving the existing task properties.
  4. The combined implementation allowed editing functionality without losing existing task fields.
  5. After resolving the conflicts, we staged and committed the result.

<p align="center">
  <img src="images/9.1conflict.png" width="800">
</p>

<p align="center">
  <img src="images/9.2conflict.png" width="800">
</p>

---

### Conflict 2: Branch Merge Conflict (dev vs feature)

- **Files affected:** Multiple project files
- **Cause:** While merging the `feature` branch into `dev`, Git detected conflicts because both branches modified overlapping parts of the project.

- **Resolution Process:**
  1. Git displayed a conflict message during the merge attempt.
  2. We opened the conflicted files in VS Code.
  3. The merge editor highlighted **Current**, **Incoming**, and **Result** sections.
  4. We manually reviewed each difference and selected the correct code blocks.
  5. After resolving all conflicts we staged the files and committed the merge.
  6. Finally, we pushed the resolved commit to the remote repository.

<p align="center">
  <img src="images/conflict-on-dev.png" width="800">
</p>

<p align="center">
  <img src="images/conflict-on-feature.png" width="800">
</p>

<p align="center">
  <img src="images/resolving.png" width="800">
</p>

<p align="center">
  <img src="images/resolving-and-push.png" width="800">
</p>

## Protected Branch
The **main branch is protected** to enforce code quality.
Rules applied:
- **Direct push disabled**: No code can be pushed directly to `main`.
- **Pull Request required**: All changes must go through a PR from `dev`.
- **Status checks**: Deployment workflows must pass before merging.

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
- **revert**: Creates a *new* commit that undoes the changes of a previous commit (safe for shared history).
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
