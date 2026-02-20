## 📘 Syncing Overleaf and GitHub: Guidelines

Most lecture materials are synchronized between **Overleaf** and **GitHub**. Understanding how to work effectively with this setup and avoid common pitfalls is essential.

### 🔗 Start Here:
Refer to the [official documentation](https://www.overleaf.com/learn/how-to/Using_Git_and_GitHub) for general instructions on using GitHub with Overleaf.

### :exclamation: Note:
As for GitHub, you can also git clone the Overleaf project locally on your machine ([official documentation](https://docs.overleaf.com/integrations-and-add-ons/git-integration-and-github-synchronization/git-integration)), but the same caveats apply concerning moving / renaming files and concerning Overleaf comments and history as described below!

**Please never link Overleaf to Dropbox.** This has led to severe problems in the past.

---

### 🚀 Quick Start

1. Click the menu icon in the top-left (![image](https://github.com/user-attachments/assets/2901535f-233b-4a23-b53e-33d518edf4d8)) to open the GitHub Sync prompt 
![image](https://github.com/user-attachments/assets/f485aee5-39b6-4871-b630-bb04de689d1e)
2. This will show whether there are changes on GitHub that need to be pulled into Overleaf (right image), or if everything is up-to-date (left image):  
![image](https://github.com/user-attachments/assets/dd971900-2e17-4250-9834-ad92061eb68a)
3. When working on Overleaf:
   - Start your session by pulling changes from GitHub, and afterwards, push from Overleaf to GitHub. (In case there are changes on Overleaf that have not been synced to GitHub yet.)
   - **Always push your changes to GitHub** at the end of your work session using a clear commit message.
4. When working on GitHub:
   - **Always pull changes into Overleaf and push from Overleaf** before editing to avoid conflicts.

---

### 📝 Best Practices & Recommendations

- **Keep Overleaf and GitHub in sync as often as feasible** to avoid divergence, and

- **Commit regularly in Overleaf.** Treat it like any collaborative Git project. Don't wait too long, and use meaningful commit messages.

- **Avoid `git rebase` unless absolutely necessary.** It rewrites history and can break sync with Overleaf.

- **Limitations and file size**: 
  - Adhere to [restrictions regarding size and number of files in an Overleaf project](https://www.overleaf.com/learn/how-to/Overleaf_plan_limits).
  - **Make sure every single Pull / Push from and into Overleaf affects at most 100 files** (see [docs here](https://docs.overleaf.com/integrations-and-add-ons/git-integration-and-github-synchronization/github-synchronization#github-synchronization-file-limits) and [here](https://docs.overleaf.com/integrations-and-add-ons/git-integration-and-github-synchronization/git-integration/advanced-git-operations#timeouts)):
    - Larger syncs may abort in the middle of pulling / pushing, which results in the changes only being halfway applied on the target (where you sync to).
    - If such a case occurs, you need to manually finish the syncing (either manually in the UI or, e.g., by cloning both sides to your local machine and synchronizing them manually on your machine).
  - **For the same reason: Keep the overall project / repo size below 100 MB**, if using GitHub sync or Git integration, or below 500 MB otherwise.
  - Overleaf projects do not support Git submodules or Git LFS.

- **Prevent line-ending conflicts:**
  - Overleaf uses [**Unix (LF)** line endings](https://www.overleaf.com/learn/how-to/What_file_encodings_and_line_endings_should_I_use%3F#Line_Endings).
  - On Windows, this mismatch can cause merge conflicts (since Windows uses different "invisible characters" for line endings).
  - The lecture_service repo uses a `.gitattributes` and `.editorconfig` file to enforce line-ending consistency (see [here](https://docs.github.com/de/get-started/git-basics/configuring-git-to-handle-line-endings)).
  - Configure your editor (e.g., RStudio) to save files with **LF** endings:  
![image](https://github.com/user-attachments/assets/f662f1c8-7b36-4962-a162-e691832927e3)

### 📝 Overleaf-only features: Comments, tracked changes, Overleaf history

- **Overleaf comments, tracked changes, and Overleaf history are preserved** when pulling from or pushing to GitHub.
  
  However, these things exist only in Overleaf and are not synced to GitHub (or your local machine or elsewhere).

- **Renaming or moving files or folders:**  
  When renaming or moving files or folders (on GH or locally) and pulling the changes into Overleaf, these changes are usually interpreted as “delete and create”, which can easily result in a loss of history, tracked changes, and comments in Overleaf.
  - Therefore, **make these specific kinds of changes inside Overleaf**, or make sure the files & folders concerned do not use comments or tracked changes, and you are fine with discarding Overleaf history.
  - See the official documentation [here](https://docs.overleaf.com/integrations-and-add-ons/git-integration-and-github-synchronization/github-synchronization#known-limitations) and [here,](https://docs.overleaf.com/integrations-and-add-ons/dropbox#what-should-i-know-before-syncing-projects) and [here](https://docs.overleaf.com/integrations-and-add-ons/git-integration-and-github-synchronization/git-integration/advanced-git-operations#known-limitations)
  - The same goes for renaming or moving the whole project folder: Please only do this inside Overleaf.

- **Splitting `.tex` files or chapters into multiple chapters?**  
  Do this directly on **Overleaf** to retain comments, tracked changes, and Overleaf history in the resulting files.

