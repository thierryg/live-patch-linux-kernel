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

## Table of contents

Plan of the document ([PDF](docs/linux-kernel-live-patching-technical-overview.pdf)). Links open the matching section of the [Markdown source](docs/linux-kernel-live-patching-technical-overview.md).

- [1. Introduction and History](docs/linux-kernel-live-patching-technical-overview.md#1-introduction-and-history)
- [2. Kernel Architecture: ftrace, klp_patch, and the Consistency Model](docs/linux-kernel-live-patching-technical-overview.md#2-kernel-architecture-ftrace-klp_patch-and-the-consistency-model)
  - [2.1 Redirection Through ftrace](docs/linux-kernel-live-patching-technical-overview.md#21-redirection-through-ftrace)
  - [2.2 The klp_patch / klp_object / klp_func Structures](docs/linux-kernel-live-patching-technical-overview.md#22-the-klp_patch--klp_object--klp_func-structures)
  - [2.3 Consistency Model and Per-Task Transition](docs/linux-kernel-live-patching-technical-overview.md#23-consistency-model-and-per-task-transition)
- [3. Anatomy of a Patch](docs/linux-kernel-live-patching-technical-overview.md#3-anatomy-of-a-patch)
  - [3.1 Source Example: Hand-Written Livepatch Module](docs/linux-kernel-live-patching-technical-overview.md#31-source-example-hand-written-livepatch-module)
  - [3.2 kpatch-build Example: Binary Diff](docs/linux-kernel-live-patching-technical-overview.md#32-kpatch-build-example-binary-diff)
  - [3.3 ELF Relocations, Shadow Variables, and Callbacks](docs/linux-kernel-live-patching-technical-overview.md#33-elf-relocations-shadow-variables-and-callbacks)
- [4. Debian / Ubuntu](docs/linux-kernel-live-patching-technical-overview.md#4-debian--ubuntu)
  - [4.1 Ubuntu: Canonical Livepatch](docs/linux-kernel-live-patching-technical-overview.md#41-ubuntu-canonical-livepatch)
  - [4.2 Debian: Locally Built kpatch](docs/linux-kernel-live-patching-technical-overview.md#42-debian-locally-built-kpatch)
- [5. RHEL / Fedora / CentOS Stream](docs/linux-kernel-live-patching-technical-overview.md#5-rhel--fedora--centos-stream)
  - [5.1 Components](docs/linux-kernel-live-patching-technical-overview.md#51-components)
  - [5.2 Implementation](docs/linux-kernel-live-patching-technical-overview.md#52-implementation)
  - [5.3 Fedora / CentOS Stream: Local Build](docs/linux-kernel-live-patching-technical-overview.md#53-fedora--centos-stream-local-build)
- [6. SUSE SLES / openSUSE](docs/linux-kernel-live-patching-technical-overview.md#6-suse-sles--opensuse)
  - [6.1 Build: Source-Based Approach (klp-ccp)](docs/linux-kernel-live-patching-technical-overview.md#61-build-source-based-approach-klp-ccp)
  - [6.2 Implementation](docs/linux-kernel-live-patching-technical-overview.md#62-implementation)
  - [6.3 openSUSE](docs/linux-kernel-live-patching-technical-overview.md#63-opensuse)
- [7. Third-Party Solutions: Oracle Ksplice, TuxCare KernelCare](docs/linux-kernel-live-patching-technical-overview.md#7-third-party-solutions-oracle-ksplice-tuxcare-kernelcare)
- [8. Complete Lifecycle](docs/linux-kernel-live-patching-technical-overview.md#8-complete-lifecycle)
  - [8.1 Loading and Transition](docs/linux-kernel-live-patching-technical-overview.md#81-loading-and-transition)
  - [8.2 Cumulative Patch (Atomic Replace)](docs/linux-kernel-live-patching-technical-overview.md#82-cumulative-patch-atomic-replace)
- [9. Traceability and Audit](docs/linux-kernel-live-patching-technical-overview.md#9-traceability-and-audit)
  - [9.1 Typical Kernel Messages](docs/linux-kernel-live-patching-technical-overview.md#91-typical-kernel-messages)
  - [9.2 auditd Rules](docs/linux-kernel-live-patching-technical-overview.md#92-auditd-rules)
  - [9.3 Normalized Inventory (Audit Script)](docs/linux-kernel-live-patching-technical-overview.md#93-normalized-inventory-audit-script)
- [10. Revert, Disable, and Rollback](docs/linux-kernel-live-patching-technical-overview.md#10-revert-disable-and-rollback)
  - [10.1 Generic Mechanism (sysfs)](docs/linux-kernel-live-patching-technical-overview.md#101-generic-mechanism-sysfs)
  - [10.2 Commands by Distribution](docs/linux-kernel-live-patching-technical-overview.md#102-commands-by-distribution)
  - [10.3 Revert Failure Cases](docs/linux-kernel-live-patching-technical-overview.md#103-revert-failure-cases)
- [11. Comparison Table](docs/linux-kernel-live-patching-technical-overview.md#11-comparison-table)
- [12. Limits, Risks, and Best Practices](docs/linux-kernel-live-patching-technical-overview.md#12-limits-risks-and-best-practices)
  - [12.1 Technical Limits](docs/linux-kernel-live-patching-technical-overview.md#121-technical-limits)
  - [12.2 Security](docs/linux-kernel-live-patching-technical-overview.md#122-security)
  - [12.3 Operational Best Practices](docs/linux-kernel-live-patching-technical-overview.md#123-operational-best-practices)
- [13. Generating a Livepatch in Detail](docs/linux-kernel-live-patching-technical-overview.md#13-generating-a-livepatch-in-detail)
  - [13.1 Build Prerequisites](docs/linux-kernel-live-patching-technical-overview.md#131-build-prerequisites)
  - [13.2 The kpatch-build Pipeline Step by Step](docs/linux-kernel-live-patching-technical-overview.md#132-the-kpatch-build-pipeline-step-by-step)
  - [13.3 Writing a "Livepatchable" Patch](docs/linux-kernel-live-patching-technical-overview.md#133-writing-a-livepatchable-patch)
  - [13.4 Source Modules and Symbol Resolution](docs/linux-kernel-live-patching-technical-overview.md#134-source-modules-and-symbol-resolution)
  - [13.5 Vendor Toolchains](docs/linux-kernel-live-patching-technical-overview.md#135-vendor-toolchains)
- [14. Signed Kernels and Modules, Secure Boot, and Lockdown](docs/linux-kernel-live-patching-technical-overview.md#14-signed-kernels-and-modules-secure-boot-and-lockdown)
  - [14.1 The Chain of Trust, from Firmware to Livepatch](docs/linux-kernel-live-patching-technical-overview.md#141-the-chain-of-trust-from-firmware-to-livepatch)
  - [14.2 Module Signature Format and Verification](docs/linux-kernel-live-patching-technical-overview.md#142-module-signature-format-and-verification)
  - [14.3 Who Signs Livepatches, Distribution by Distribution](docs/linux-kernel-live-patching-technical-overview.md#143-who-signs-livepatches-distribution-by-distribution)
  - [14.4 Signing Your Own Livepatch (MOK + sign-file)](docs/linux-kernel-live-patching-technical-overview.md#144-signing-your-own-livepatch-mok--sign-file)
  - [14.5 Signed Drivers, Lockdown, and Hardening](docs/linux-kernel-live-patching-technical-overview.md#145-signed-drivers-lockdown-and-hardening)
- [15. Chain of Trust, PKI, Signature Formats, and Custom Secure Boot](docs/linux-kernel-live-patching-technical-overview.md#15-chain-of-trust-pki-signature-formats-and-custom-secure-boot)
  - [15.1 End-to-End Workflow with a PKI](docs/linux-kernel-live-patching-technical-overview.md#151-end-to-end-workflow-with-a-pki)
  - [15.2 Signature Formats](docs/linux-kernel-live-patching-technical-overview.md#152-signature-formats)
  - [15.3 With or Without Secure Boot?](docs/linux-kernel-live-patching-technical-overview.md#153-with-or-without-secure-boot)
  - [15.4 Secure Boot with Your Own UEFI Keys](docs/linux-kernel-live-patching-technical-overview.md#154-secure-boot-with-your-own-uefi-keys)
  - [15.5 Signing a Module by Hand](docs/linux-kernel-live-patching-technical-overview.md#155-signing-a-module-by-hand)
  - [15.6 Signing via DKMS](docs/linux-kernel-live-patching-technical-overview.md#156-signing-via-dkms)
  - [15.7 Alternatives to DKMS, and Signing](docs/linux-kernel-live-patching-technical-overview.md#157-alternatives-to-dkms-and-signing)
- [16. Glossary](docs/linux-kernel-live-patching-technical-overview.md#16-glossary)
- [17. Index](docs/linux-kernel-live-patching-technical-overview.md#17-index)
  - [Reference Sources](docs/linux-kernel-live-patching-technical-overview.md#reference-sources)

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
