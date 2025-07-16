The service repo provides various GitHub Actions which aim to automate common tasks and fix common issues.

The original workflows live in `service/github/workflows/` as `.yaml` files from where they are copied to the respective lecture repos using `service/scripts/update-service.sh` from within a lecture repo.

Some of these workflows create pull requests which show up with the `[Automated]` prefix in a lecture repo.  
Please keep an eye out on these and merge them as soon as possible.

Also note that most actions can be triggered manually from the "Actions" menu on GitHub:

![](img/actions-trigger.png)

## Setup (one-time per repository)

GitHub Actions need permissions to create pull requests on their respective repository:

- On the repository page, go to Settings -> Actions -> General, e.g. https://github.com/slds-lmu/lecture_i2ml/settings/actions for I2ML
- Scroll down to "Workflow Permissions"
- Enable **Read and write permissions**
- Enable **Allow GitHub Actions to create and approve pull requests**

## Updating `latex-math`

Workflow file: `update-latex-math.yaml`

This workflow performs one simple action: Download `latex-math` from its GitHub repo and put it in the lecture repo.
As of early 2025, this is achieved with a single line of `curl` and `tar`:

```sh
curl -sL https://api.github.com/repos/slds-lmu/latex-math/tarball/master | tar -xz --directory=latex-math/ --strip-components=1
```

Please note that this command may fail on macOS where `tar` is not GNU `tar` but BSD `tar`.  
It's a whole thing.

Just use this workflow on GitHub to update `latex-math`.  
Please.

## Checking things compile

These workflows use the `lecture_service` repo fully by reproducibly cloning the lecture, installing LaTeX (and R) dependencies to compile everything, and then... compile everything.  
This workflow also creates a check-badge included at the top of the README.md, which shows a failure (red) if **at least one** slide does not compile without error.

### Everything

- Workflow: `render-lecture-slide-status.yaml`
- Goal: Check if all slides compile
- Creates website pushed to GitHub Pages, see e.g. [here for I2ML](https://slds-lmu.github.io/lecture_i2ml/) (also linked from the lecture README)
- Overview pages tabulates all slides and indicates whether they compile or not
  - If they don't, it tries to show the salient error message from the log file
  - Also links to rendered slide PDF, giving a live preview of the current slide

### In PRs

- Workflow: `pr-slide-check.yaml`
- Goal: Easily see if PR breaks one or many slides
- Similar to previous workflow
- Output is a simplified Markdown-only table that is attached as a comment on PRs
