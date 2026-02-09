## General Rules and Code Style

- Use R, not Python
- Use English comments and variable names, no German
- Write clean, readable, good code, which can later be worked on by other people
- Connect to the notation of the lecture, don't come up with "new terms" – if not needed.
- Don't copy-paste things over 50 times. If we have the same plot or experiment many times in a very similar form, at least mention it! 
  Copy-pasting 1-2 times is absolutely fine, but you can always ask. 
  If we have a "10 line somewhat complicated simulation code" that we use in many chunks, it might be time to create a service function.
  Actively help to create, maintain, and improve library function for often-needed code (e.g. `vistool`). 

## Filenames and Paths

- Always assume the current working directory is the directory of the script (so `rsrc`)
- R files are always named according to the results they produce. Example: `rsrc/bernoulli-loss.R` generates `figure/bernoulli-loss.png`
- For animations, it is allowed to put "-1", "-2" at the end.  
- If you really need to generate multiple output files in one R file that CAN be ok (because you avoid code duplication), but the prefixes of the R file and results must coincide
- If it is unclear in the LaTeX file where a result comes from (e.g. the producing code file) add a comment! 
- Of course, this SHOULD BE CLEAR due to the filename rule above! Adhere to that! But in any other case, add a comment!

## Reproducibility

- Always seed the code in the beginning with `set.seed()`
- Load all libraries in the header of the file
- Final check of code: Run it in a clean R session or with `Rscript --vanilla`, to see that it is indeed runnable and self-contained/reproducible. Do NOT rely on the temporary settings in your current session. Also, learn how to configure RStudio to avoid this and similar problems.

## Documentation and Comments

- Each file has a short "header" that roughly explains what happens. 
- At least 1-5 lines. 
- Try to write self-documenting code, then you can use comments sparingly.  
- **DO NOT** comment lines in a trivial manner:
  ```r
 	# perform resampling
 	resample(learner, task, resampling)
  ```
- OTOH 100 lines of complicated, technical crap without any comments are surely also not ok
- Comments for blocks of code "now we do the following" can be good

## Tables

- Store tables at the end of your script as a mini .tex file, in subfolder "<chunk>/tables" 
- Use `kableExtra` to create the latex table
- If you produce numbers (in tables) think about significant/relevant digits. 
  Usually, this might be "2-3 digits after the dot", not 10

## Plots

- For plots directly supported by vistool, use [vistool](https://github.com/slds-lmu/vistool) 
  If you can produce the main parts of a plot with vistool, then simply have to add a few extra ggplot layers, do that.
- Use `ggplot2` as a default, nearly always
- For some plots, it might be ok to use "plots from packages" or "base R plots", but only do that if necessary
- Plots are saved at the end of a file, to `../figure/` (see rule for filenames above)
- Try to make plot and axis labels somewhat consistent and large enough.
  Look in other parts of the chunk, or even the chapter.             
  Very often, we have things like "MSE" or so on the axis, use one form for this. 
- Use the symbols for Greek letters, don't write `"theta"`. 
  See for example [this article](https://adventuresindata.netlify.app/post/2019-01-27-plotmath-in-ggplot2/) or the [latex2exp package](https://www.stefanom.io/development/2022/02/09/latex2exp.html)
- There is a Makefile `lecture_XYZ/slides/R.mk` used to execute all `fig-*.R` scripts to recreate figures. 
  This has not been touched in a while and needs to be documented better (here?).

## ML Examples, Simulation Studies, Mini Benchmarks

- For ML examples, use `mlr3`. 
- Especially for some form of "multiple model benchmark", "param tuning" or "param sweeps", etc. 
- For some things, directly calling into the package of the learner can be simpler, but if code becomes longer and mlr3 shortens it, use `mlr3`
- Simulation studies are often more difficult than one things, and the devil is in the details. We don't want wrong results on slides, 
  actively ask for and ensure a review with your supervisor (BB, LB, GC, etc.)
 
