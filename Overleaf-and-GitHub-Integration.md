## 📘 Syncing Overleaf and GitHub: Guidelines

Most lecture materials are synchronized between **Overleaf** and **GitHub**. Understanding how to work effectively with this setup and avoid common pitfalls is essential.

### 🔗 Start Here:
Refer to the [official documentation](https://www.overleaf.com/learn/how-to/Using_Git_and_GitHub) for general instructions on using GitHub with Overleaf.

---

### 🚀 Quick Start

1. Click the menu icon in the top-left (![image](https://github.com/user-attachments/assets/2901535f-233b-4a23-b53e-33d518edf4d8)) to open the GitHub Sync prompt 
![image](https://github.com/user-attachments/assets/f485aee5-39b6-4871-b630-bb04de689d1e)
2. This will show whether there are changes on GitHub that need to be pulled into Overleaf (right image), or if everything is up-to-date (left image):  
![image](https://github.com/user-attachments/assets/dd971900-2e17-4250-9834-ad92061eb68a)
3. When working on Overleaf:
   - Start your session by pulling changes from GitHub.
   - **Always push your changes to GitHub** at the end of your work session using a clear commit message.
4. When working on GitHub:
   - **Always pull changes into Overleaf** before editing to avoid conflicts.

---

### 📝 Best Practices & Recommendations

- Keep Overleaf and GitHub in sync as often as feasible to avoid divergence.

- **Avoid `git rebase` unless absolutely necessary.** It rewrites history and can break sync with Overleaf.
  
- **Prevent line-ending conflicts:**
  - Overleaf uses [**Unix (LF)** line endings](https://www.overleaf.com/learn/how-to/What_file_encodings_and_line_endings_should_I_use%3F#Line_Endings).
  - On Windows, this mismatch can cause merge conflicts (since Windows uses different "invisible characters" for line endings).
  - The lecture_service repo uses a `.gitattributes` and `.editorconfig` file to enforce line-ending consistency (see [here](https://docs.github.com/de/get-started/git-basics/configuring-git-to-handle-line-endings)).
  - Configure your editor (e.g., RStudio) to save files with **LF** endings:  
![image](https://github.com/user-attachments/assets/f662f1c8-7b36-4962-a162-e691832927e3)

- **Commit regularly in Overleaf.** Treat it like any collaborative Git project. Don't wait too long, and use meaningful commit messages.

- **Overleaf comments are preserved** when pulling content from GitHub—unless the file is deleted.

- **Never link Overleaf to Dropbox.** Per [Overleaf's documentation](https://www.overleaf.com/learn/how-to/Dropbox_Synchronization), renaming or moving files via Dropbox may lead to **loss of history, comments, and tracked changes**.

- **Renaming or moving files:**  
  Perform these operations on **GitHub**, then **pull** the changes into Overleaf.

- **Splitting `.tex` files or chapters into multiple chapters with Overleaf comments?**  
  Do this directly on **Overleaf** to retain comments in the resulting files.

- **Limitations and file size**: 
  - Overleaf states that you may encounter technical limitations when working with very large projects and recommends a maximum project size of 500 MB, or less than 100 MB if using [GitHub sync](https://www.overleaf.com/learn/how-to/GitHub_Synchronization) or [Git integration](https://www.overleaf.com/learn/how-to/Git_integration).
  - Overleaf projects do not support Git submodules or Git LFS.
  - Adhere to [restrictions regarding size and number of files in an Overleaf project](https://www.overleaf.com/learn/how-to/Overleaf_plan_limits).
