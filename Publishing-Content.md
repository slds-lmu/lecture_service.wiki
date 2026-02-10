Content is published manually on the respective course websites, such as https://github.com/slds-lmu/i2ml corresponding to https://github.com/slds-lmu/lecture_i2ml.

The general structure should follow

- `lecture_XYZ/<content>`: Where source files for material lives and is actively being worked on.
- `lecture_XYZ/<content>_pdf`: Where finalized versions in static PDF form live to be viewed.

## Slides

- Finalized slides are compiled via `make release` in each `lecture_XYZ/<chapter>/` directory
- This recompiles and copies the PDF files to `lecture_XYZ/slides-pdf`.

In the respective course website, these PDFs are linked (e.g. https://github.com/slds-lmu/i2ml/blob/313d360c4f9d0279431ac959910111fe6f3a5517/content/chapters/04_evaluation/04-04-test.md?plain=1#L15).

### Literature list

- Can be created with `make literature` (see [Slides-Compilation](https://github.com/slds-lmu/lecture_service/wiki/Slides-Compilation#literature-list))
- The compiled lists are be copied to `slides-pdf` (included in `make copy`)
- `make release` handles both compilation and copying

## Exercises

- 

## Cheatsheets

- Compiled cheatsheets should be copied to `cheatsheets-pdf`, analogously to slides and exercises.
