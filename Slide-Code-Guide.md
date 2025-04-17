## General Code Rules

- **Language**: Use R not Python, only use English comments and var names, no German
- Write clean, readable good code, which can later be worked on by other ppl
- Connect to the notation of the lecture, don't come up with "new terms" – if not needed.


- **Filenames**: R files are always named as the results they produce. 
  - For animations, it is allowed to put "-1", "-2".  
  - If you really need to generate multiple output files in one R file that CAN be ok (because you avoid code duplication), but the prefixes of the R file and results must coincide
- If it is unclear in the LaTeX file where a result comes from (e.g. the producing code file) add a comment! 
  - Of course, this SHOULD BE CLEAR due to the filename-rule above! Adhere to that! But in any other case, add a comment!

## Reproducibility 
- Always seed the code in the beginning with `set.seed()`
- Load all libraries in the header of the file
- Always assume the current working directory is the directory of the script (e.g. in `rsrc`)
- Make sure your script runs cleanly and produces all results automatically. 
  Best check is to run it in a clean R session. Or even better with RScript. 
  Do NOT rely on the temporary settings in your current session. Also learn how to configure RStudio to avoid this and similar problems
 





- Don't copy-paste things over 50 times. 
  - If we have the same plot or experiment many times in very similar form at least mention it! 
  - Copy-pasting 1-2 times is absolutely fine, but you can always ask. If we have a "10 line somewhat complicated simulation code" that we use in many chunks, it might be time to create a service function.
- Final check of code: Please run the code in a clean R session or with `Rscript --vanilla`, to see that it is indeed runnable and self-contained/reproducible. 
  - The "--vanilla" option ensures that reproducibility does not depend on the contents of people's `.Rprofile` etc. 

- For plots, usually prefer ggplot2. 
  - For some plots it might be ok to use "plots from packages" or "base R plots", but only do that if necessary

- For ML examples, use `mlr3`. 
  - Especially for some form of "multiple model benchmark", "param tuning" or "param sweeps", etc. 
  - For some things, directly calling into the package of the learner can be simpler, but if code becomes longer and mlr3 shortens it, use `mlr3`.

## Documentation and Comments

- Each file has a short "header" that roughly explains what happens. 
  - At least 1-5 lines. 
  - Try to write self-documenting code, then you can use comments sparingly.  

- **DO NOT** comment lines in a trivial manner:
  ```r
 	# perform resampling
 	resample(learner, task, resampling)
  ```
- Comments for blocks of code "now we do the following" can be good.

## Tables

- Tables and plots are saved at the end of the file. 
  - ALSO tables are always stored as `.tex` files. Use `kable` / `kableExtra` / `xtable` for the latter.
- If you produce numbers (in tables) think about significant/relevant digits. 
  - Usually, this might be "2-3 digits after the dot", not 10

## Plots

- These figure producing R-files should save their respective figures to `../figure/`. 
  - The file name is ideally descriptive / standardized such that this comment is not necessary (preferred!)
  - Example: `rsrc/bernoulli-loss.R` generates `figure/bernoulli-loss.png`
- If you create a new plot or change an existing plot, you need to commit your changes of the R-files as well as the corresponding pdf-files. 
- Try to make labels (of axes) somewhat consistent and large enough. 
- Do look in other parts of the chunk, or even the chapter. 
  - Very often we have things like "MSE"  or so on the axis, use one form for this. 
  - Use the symbols for greek letters, don't write "theta".
  See for example [this article](https://adventuresindata.netlify.app/post/2019-01-27-plotmath-in-ggplot2/) or the [latex2exp package](https://www.stefanom.io/development/2022/02/09/latex2exp.html)



There is a Makefile `lecture_XYZ/slides/R.mk` used to execute all `fig-*.R` scripts to recreate figures.
This has not been touched in a while and needs to be documented bettere (here?).


### `vistool`

[vistool](https://github.com/slds-lmu/vistool) is an R package developed specifically to provide figures for commonly needed contexts to avoid having to re-invent the same simulation / optimization wheel on a regular basis.

- Use `vistool` for response surfaces (2D, 3D), optimization traces, and loss functions. 
- Consider mentioning that the tool should be extended if a plot type appears again and again.

-> Before you start writing code for a figure in a lecture, ask yourself "can I use `vistool` for this?" first.
