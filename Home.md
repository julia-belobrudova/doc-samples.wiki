# Technical Writer's Reference Guide: Git and GitHub
[GitHub](https://github.com)

[AWS Cloud](https://www.google.com/url?sa=t&source=web&rct=j&opi=89978449&url=https://aws.amazon.com/&ved=2ahUKEwjXmdrIrPOLAxVK2AIHHcfJAO0QFnoECB0QAQ&usg=AOvVaw10TqNx6EBJNugFGyuTZwOa)

>Note:

## Chapter 1: Differences Between Git and GitHub
### Git
- Git is a **distributed version control system** (DVCS) used to track changes in code and content.
- It enables **local version control**, allowing users to work offline.
- Supports **branching, merging, and history tracking** for code and documentation.
- Used via **command-line interfaces (CLI)** or GUI tools.

### GitHub
- GitHub is a **cloud-based platform** for hosting and collaborating on Git repositories.
- Provides **a web interface** for managing repositories, pull requests, and issues.
- Offers additional features like **GitHub Actions, Wikis, and Discussions**.
- Allows **team collaboration and access control** for repositories.

---
## Chapter 2: Writing Documentation in GitHub Wiki Using Markdown
GitHub Wiki is a feature that allows users to create documentation using Markdown. Follow these steps to write effective documentation:

### 2.1 Creating a Wiki Page
1. Navigate to your repository on GitHub.
2. Click on the **Wiki** tab.
3. Click **Create the first page** (if the Wiki is not set up yet).
4. Enter content using **Markdown syntax**.
5. Click **Save Page**.

### 2.2 Basic Markdown Syntax for Documentation
- **Headings:** Use `#`, `##`, `###` for heading levels.
  ```markdown
  # Heading 1
  ## Heading 2
  ### Heading 3
  ```
- **Bold and Italics:**
  ```markdown
  **Bold Text**
  *Italic Text*
  ```
- **Lists:**
  ```markdown
  - Item 1
  - Item 2
    - Sub-item
  ```
- **Code Blocks:**
  ```markdown
  ```python
  print("Hello World")
  ```
  ```
- **Links:**
  ```markdown
  [GitHub](https://github.com)
  ```
- **Tables:**
  ```markdown
  | Column 1 | Column 2 |
  |----------|----------|
  | Value 1  | Value 2  |
  ```
---
## Chapter 3: Essential Git Commands

| Command  | Description |
|----------|------------|
| `git add <file>` | Stages a file for commit. |
| `git commit -m "message"` | Commits changes to the repository. |
| `git push origin <branch>` | Pushes commits to GitHub. |
| `git branch <name>` | Creates a new branch. |
| `git checkout <branch>` | Switches to another branch. |
| `git merge <branch>` | Merges a branch into the current branch. |
| `git stash` | Temporarily saves changes without committing. |
| `git tag <tagname>` | Tags a commit. |
| `git rebase <branch>` | Reapplies commits on top of another branch. |

---
## Chapter 4: Using Git and GitHub for Documentation
### 4.1 Storing Documentation in GitHub
- Store documentation files in a GitHub repository, typically in a `docs/` folder.
- Use Markdown (`.md`) files for text-based documentation. Markdown is a lightweight markup language that allows writers to format text easily using simple syntax. It supports headings, lists, links, tables, and code blocks, making it ideal for documentation.
- Keep documentation updated with version control. Version control ensures that all changes to documentation are tracked, allowing users to revert to previous versions if needed. It also enables collaboration by maintaining a history of edits and contributions.

### 4.2 Collaborating on Documentation
- **Use branches to create and edit documentation separately before merging.**
  - Create a new branch using `git branch <branch-name>` and switch to it using `git checkout <branch-name>` or `git switch <branch-name>`.
  - Make and commit changes within this branch to avoid affecting the main branch.
  - Once changes are finalized, merge them into the main branch using `git merge <branch-name>`.

- **Create pull requests to propose and review changes.**
  - After pushing a branch to GitHub using `git push origin <branch-name>`, navigate to the repository on GitHub.
  - Click on the **Pull Requests** tab and select **New Pull Request**.
  - Choose the branch you pushed and compare it against the main branch.
  - Add a title and description to summarize the changes.
  - Click **Create Pull Request**.
  - Reviewers can add comments, request changes, or approve the PR.
  - Once approved, merge the PR by clicking **Merge Pull Request**.
  - Delete the feature branch if no longer needed using `git branch -d <branch-name>` locally and `git push origin --delete <branch-name>` remotely.

- **Use issues to track documentation updates and improvements.**
  - Open an issue in GitHub to report documentation updates, errors, or feature requests.
  - Assign team members, set labels, and prioritize tasks within the issue tracker.
  - Close issues once the related documentation has been updated and merged.

### 4.3 Publishing Documentation
- **Use GitHub Pages to publish Markdown-based documentation.**
  - Navigate to the repository settings in GitHub.
  - Scroll down to the **GitHub Pages** section.
  - Under **Source**, select `main` (or another preferred branch) and specify `/docs` as the directory.
  - Click **Save** to enable GitHub Pages.
  - Your documentation will be accessible at `https://<username>.github.io/<repository-name>/`.

- **Configure the `docs/` directory as the documentation source.**
  - Store all Markdown (`.md`) documentation files inside the `docs/` folder.
  - Ensure an `index.md` or `README.md` file is present as the main landing page. The `index.md` or `README.md` file serves as the entry point for the documentation. When users visit the repository or GitHub Pages site, this file is displayed as the default homepage, guiding them to the rest of the documentation.
  - Use `git add docs/`, `git commit -m "Update documentation"`, and `git push origin <branch>` to push updates.

- **Use GitHub Wiki for structured documentation within repositories.**
  - Navigate to the **Wiki** tab of your GitHub repository.
  - Click **New Page** to create a structured document.
  - Use Markdown to format content and link pages together.
  - GitHub Wiki provides version history, allowing you to track edits over time.

By following these practices, technical writers can effectively manage and publish documentation using Git and GitHub.


