The service repo provides various GitHub Actions which aim to automate common tasks and fix common issues.

The original workflows live in `service/github/workflows/` as `.yaml` files from where they are copied to the respective lecture repos using `service/scripts/update-service.sh` from within a lecture repo.

Some of these workflows create pull requests which show up with the `[Automated]` prefix in a lecture repo.  
Please keep an eye out on these and merge them as soon as possible.

Also note that most actions can be triggered manually from the "Actions" menu on GitHub:

![](img/actions-trigger.png)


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

## Fixing Figure Paths

Workflow file: `fix-figure-paths.yaml`

Due to the [Overleaf integration](Slides#overleaf-integration)], it's very common for people to rely on Overleafs tab-completion for figures in slide folders.  
Unfortunately, this breaks local slide rendering as the `slides/` prefix in the file path is only resolved correctly on Overleaf.

When trying to compile slides locally, this _will_ cause an error.

Long story short, we can fix it with this `sed`/`find` oneliner to remove the `slides` portion from any path containing a `figure` portion in all `*.tex` files in the repos `slides` folder:

```
sed -i -E "s\slides/[0-9a-z-]+/figure\figure\g" $(find slides -iname "*.tex")
```

This assumes GNU `sed` and `find`.


## Checking things compile

These workflows use the `lecture_service` repo fully by reproducibly cloning the lecture, installing LaTeX (and R) dependencies to compile everything, and then... compile everything.

### Everything

Workflow: `render-lecture-slide-status.yaml`

### In PRs

Workflow: `pr-slide-check.yaml`
