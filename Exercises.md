## Structure

- Exercises are organized chapter-wise. Each folder will contain
  - a subdirectory `figure` for plots,
  - a subdirectory `ex_rnw` that contains .Rnw files with single exercises (prefixed with `ex_`) and associated solutions (prefixed with sol `sol_`),
  - one or multiple exercise sheets (prefixed with `ex_`) and associated solutions (prefixed with `sol_`), sourcing the single snippets from `ex_rnw`,
  - a collection file (prefixed with `collection_`) that assembles all exercises for the given topic (those currently used in the exercise sheets, further existing material, ideas, URLs, ...)

## Compilation

Compiling the slides should be done via the Makefile: Type `make all` and it will render all exercises, solutions and collection files, or `make <FILE>.pdf` to render a specific file `<FILE>.Rnw`.

`make` will automatically move a copy of the compiled `ex_` and `sol_` PDFs (i.e., those that will appear on the website) to the `exercises-pdf` directory. From there, files can be copied into the respective course website repository in case of a new release.

When creating new exercise sheets or collection files, please use the setup provided in `style/preamble_ueb.Rnw` and `style/preamble_ueb_coll.Rnw`. 
These files should be centrally collected in [lecture_service/service/style](https://github.com/slds-lmu/lecture_service).
