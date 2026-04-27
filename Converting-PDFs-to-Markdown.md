For extracting text from book or paper PDFs into Markdown, use dedicated PDF-to-Markdown/OCR tools instead of manually copying text from the PDF. This may be useful when preparing source material for LLM assistance (e.g., when working on slides or exercises).

Recommended tools:

* [Nougat](https://github.com/facebookresearch/nougat): Nougat is good for math-heavy documents, as it produces Markdown with editable LaTeX formatted math. *However, it does **not** extract figures.*
* [MinerU](https://github.com/opendatalab/MinerU): Good for longer, structurally complex PDFs. It can output Markdown and JSON, preserve reading order, remove common artifacts such as headers/footers and extract figures. *However, it also extracts formulae (!) and tables as image assets.*

#### Combining `nougat` and `MinerU`

For math-heavy PDFs with (many) important figures, it may be worth combining the two:

1. Use `nougat` as the primary text conversion tool.

2. Use `MinerU` as a figure extraction tool: `MinerU` extracts figures and stores structured metadata such as captions, page positions, and image paths in `content_list.json`.

3. Stitch the two outputs together (i.e., let an LLM stich them together). Keep the `nougat` Markdown as the text source, then insert the extracted images before the matching `Figure X.Y:` captions.

#### Example:

```bash
nougat path/to/book.pdf -o nougat-output/ # Convert PDF text/math

mineru -p path/to/book.pdf -o mineru-output/ -b pipeline -m txt -l en # Extract figures and layout metadata
```
