# Linux Kernel Live Patching (Livepatch)

A technical overview of Linux kernel live patching: replacing kernel
functions in memory, without a reboot, through ftrace and the upstream
livepatch subsystem (Linux ≥ 4.0).

It covers the kernel mechanism (ftrace redirection, `klp_patch` /
`klp_object` / `klp_func`, the per-task consistency model), the anatomy of
a patch (hand-written livepatch module, `kpatch-build` binary diff,
`.klp.rela` relocations, shadow variables, callbacks), deployment on
Debian/Ubuntu (Canonical Livepatch), RHEL/Fedora (kpatch) and SUSE
(kernel-livepatch), third-party solutions (Ksplice, KernelCare), the full
lifecycle, traceability, revert and rollback, limits and best practices,
building a livepatch in practice, and signing under Secure Boot with the
chain of trust and PKI.

## Documents

| File | Description |
| :--- | :--- |
| [docs/linux-kernel-live-patching-technical-overview.pdf](docs/linux-kernel-live-patching-technical-overview.pdf) | The overview, in English (generated) |
| [docs/linux-kernel-live-patching-technical-overview.md](docs/linux-kernel-live-patching-technical-overview.md) | Its Markdown source |
| [docs/diagrams/](docs/diagrams/) | Figures, as Graphviz `.dot` sources |
| [docs/style.css](docs/style.css) | Print stylesheet (A4, page numbers) |
| [docs/build-pdf.sh](docs/build-pdf.sh) | Markdown → PDF build script |
| [docs/fr/linux-kernel-live-patching-technical-overview.fr.pdf](docs/fr/linux-kernel-live-patching-technical-overview.fr.pdf) | Original French version |

## Building the PDF

```sh
docs/build-pdf.sh                       # -> docs/linux-kernel-live-patching-technical-overview.pdf
docs/build-pdf.sh SOURCE.md OUTPUT.pdf  # any other Markdown file
PDF_ENGINE=weasyprint docs/build-pdf.sh # force WeasyPrint instead of Chrome
```

The pipeline is:

1. `docs/diagrams/*.dot` → SVG with Graphviz `dot`;
2. Markdown + `style.css` → self-contained HTML with pandoc (table of contents,
   syntax highlighting, embedded figures);
3. HTML → PDF with headless Chrome/Chromium (≥ 131 for page numbers), or
   WeasyPrint as a fallback.

Intermediate files go to `docs/build/` (ignored by git).

### Requirements

| Tool | Debian/Ubuntu package |
| :--- | :--- |
| pandoc ≥ 2.9 | `pandoc` |
| Graphviz | `graphviz` |
| Chrome/Chromium, or WeasyPrint | `chromium` / `google-chrome-stable`, or `weasyprint` |
| DejaVu fonts | `fonts-dejavu` |
