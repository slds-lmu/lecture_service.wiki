Content is published manually on the respective course websites, such as https://github.com/slds-lmu/i2ml corresponding to https://github.com/slds-lmu/lecture_i2ml.

The general structure should follow

- `lecture_XYZ/<content>`: Where source files for material lives and is actively being worked on.
- `lecture_XYZ/<content>_pdf`: Where finalized versions in static PDF form live to be viewed.

## Slides

- Finalized slides are compiled via either
  - the Makefile target `make all` or
  - the `lecheck` CLI with `--pdf-copy`
- either recompiles and copies the PDF files to `lecture_XYZ/slides-pdf`.

In the respective course website, these PDFs are linked (e.g. https://github.com/slds-lmu/i2ml/blob/313d360c4f9d0279431ac959910111fe6f3a5517/content/chapters/04_evaluation/04-04-test.md?plain=1#L15).

### Literature list

The compiled literature lists (see [here](https://github.com/slds-lmu/lecture_service/wiki/Slides-Compilation#literature-list)) are be copied to `slides-pdf`

## Exercises

- 

## Cheatsheets

- Compiled cheatsheets should be copied to `cheatsheets-pdf`, analogously to slides and exercises.
