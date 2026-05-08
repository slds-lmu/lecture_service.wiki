### Converting book PDFs to Markdown

When preparing source material (book or paper PDFs) for LLM assistance, use dedicated PDF-to-Markdown tools instead of manually copying.

We recommend [MinerU](https://github.com/opendatalab/MinerU).
It converts formulae to LaTeX, preserves reading order, removes common header/footer artificats and extracts figures.

Install via [`uv`](https://docs.astral.sh/uv/):

```bash
# pip install uv # (if needed)
uv pip install -U "mineru[all]"
```

Convert one PDF or a directory of PDFs into a raw MinerU output tree:

```bash
mineru -p path/to/book.pdf -o path/to/output/ -b hybrid-auto-engine -l en --formula true --table true
mineru -p path/to/pdf_directory -o path/to/output/ -b hybrid-auto-engine -l en --formula true --table true
```

Notes:

* `--formula true` is the important setting for PDFs with math. It inserts formulas as LaTeX math directly instead of only including them as ordinary visual content (JPG images). NB: All formulae are still saved as JPG images! After conversion, you probably want to remove those (see the cleanup notes below).
* `--table true` keeps table parsing enabled. MinerU generally writes tables as HTML in the Markdown.
* Use the `hybrid-auto-engine` backend for the best results (if possible, requires a modern GPU, best to just try it if unsure). `-b pipeline` is a lower-resource fallback that can run CPU-only, but produces noticeably worse results.

#### Cleaning up MinerU's output

MinerU writes nested output folders and keeps many intermediate files.
To prune an existing output folder in place, use something like:

```python
import re
from pathlib import Path
from urllib.parse import unquote, urlparse

ROOT = Path("path/to/mineru_or_markdown_output")
DRY_RUN = True  # change to False after the printed removal list looks good

# MinerU writes formula/image crops as JPG files
IMAGE_EXTENSIONS = {".jpeg", ".jpg"}

DEBUG_SUFFIXES = (
    "_content_list.json",
    "_content_list_v2.json",
    "_layout.pdf",
    "_middle.json",
    "_model.json",
    "_origin.pdf",
    "_span.pdf",
)

# these cover the image reference forms MinerU emits in Markdown:
MARKDOWN_IMAGE_RE = re.compile(r"!\[([^\]]*)\]\(([^)]+)\)") # ![alt text](images/example.jpg)
HTML_IMAGE_RE = re.compile(r"<img\b[^>]*\bsrc=['\"]([^'\"]+)['\"]", re.IGNORECASE) # <img src="images/example.jpg">

def markdown_url(raw_reference):
    """Return the URL/path part from a Markdown image reference."""
    reference = raw_reference.strip()
    if not reference:
        return ""
    # Markdown allows both `image.jpg "title"` and `<image with spaces.jpg>`.
    if reference.startswith("<") and ">" in reference:
        return reference[1 : reference.index(">")]
    return reference.split(maxsplit=1)[0]

def local_image_path(markdown_file, raw_reference):
    """Return the local image path referenced by Markdown, or None."""
    reference = markdown_url(raw_reference)
    parsed = urlparse(reference)
    if not parsed.path or parsed.scheme or reference.startswith(("/", "#")):
        return None # remote URLs, absolute paths, and anchor-only links should not protect any local file from deletion
    image_path = (markdown_file.parent / unquote(parsed.path)).resolve()
    if image_path.suffix.lower() not in IMAGE_EXTENSIONS:
        return None # ignore query strings and anchors before comparing with local filenames
    return image_path

def markdown_image_references(markdown_file):
    text = markdown_file.read_text(encoding="utf-8", errors="ignore")
    for match in MARKDOWN_IMAGE_RE.finditer(text):
        yield match.group(2)
    for match in HTML_IMAGE_RE.finditer(text):
        yield match.group(1)

def collect_referenced_images(root):
    referenced = set()
    for markdown_file in root.rglob("*.md"):
        for raw_reference in markdown_image_references(markdown_file):
            image_path = local_image_path(markdown_file, raw_reference)
            if image_path is not None:
                referenced.add(image_path)
    return referenced

def remove_file(path, label):
    action = "would remove" if DRY_RUN else "removing"
    print(f"{action} {label}: {path}")
    if not DRY_RUN:
        path.unlink()

def remove_empty_dir(path, label):
    action = "would remove" if DRY_RUN else "removing"
    print(f"{action} {label}: {path}")
    if not DRY_RUN:
        path.rmdir()

if not ROOT.exists():
    raise SystemExit(f"ROOT does not exist: {ROOT}")
referenced_images = collect_referenced_images(ROOT)

for path in ROOT.rglob("*"):
    if not path.is_file():
        continue
    if path.suffix.lower() in IMAGE_EXTENSIONS and path.resolve() not in referenced_images:
        remove_file(path, "unreferenced image")
    if path.name.endswith(DEBUG_SUFFIXES):
        remove_file(path, "debug file")

# remove the deepest `images` folders first, so nested empty folders do not prevent their parents from being removed
image_dirs = sorted(ROOT.rglob("images"), key=lambda path: len(path.parts), reverse=True)
for path in image_dirs:
    if path.is_dir() and not any(path.iterdir()):
        remove_empty_dir(path, "empty image folder")
```

The script deletes:

* JPG/JPEG images that are not referenced by any Markdown file under `ROOT`.
* Common MinerU debug/intermediate files.
* Empty folders named `images`.
