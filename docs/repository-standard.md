# Machine Repository Standard

Approved by the team as the machine repository documentation standard. The TE1108 Silicone Station implementation reviewed for approval is recorded in commit `b121b01`.

Use the same documentation layout for each machine. Keep the existing TwinCAT solution and engineering project folders in their established locations. Add the documentation and support files below to the machine repository.

```text
docs/
├── README.md
├── repository-standard.md
├── guides/
│   └── README.md
├── software-documentation/
│   └── README.md
├── electrical/
│   ├── README.md
│   └── drawings/
├── manuals/
│   └── README.md
├── releases/
│   ├── README.md
│   └── template.md
└── utilities/
    └── README.md
```

## Naming and ownership

- Use English for repository-authored documentation, headings and navigation. Preserve official filenames, product names, code identifiers and supplier PDFs as issued.
- Use the same lowercase folder names and README entry points on every machine. Use lowercase kebab-case for new machine-specific filenames and child folders. Device and utility names belong inside the fixed sections, for example `guides/ivek-web-launcher.md` or `utilities/ivek-web-launcher/`. Keep vendor project and executable names required by existing tools.
- Keep the standard sections even when an item does not apply. Use each section's README to link available material or record its status. Git tracks files, so include a README wherever an empty directory needs to appear in a checkout.

## Contents

| Section | Contents |
| --- | --- |
| guides | Engineering PC and IPC setup, installation and recovery steps, commissioning tests and expected results |
| software-documentation | Controlled design specifications and revisions |
| electrical | Drawing index, released PDF revisions and the location of the editable source |
| manuals | Manufacturer, model, document revision and official manual or link |
| releases | One record per release linking the source revision, software versions, drawings, deployment packages and verified test results |
| utilities | Source, dependencies and build instructions for machine utilities |

For each release, identify the exact package by filename, version and SHA-256. Use the team's approved artifact storage, such as a GitHub Release or Git LFS. Keep credentials and machine-local diagnostics out of Git. Record machine-specific installation observations separately from project defaults. Update documents through a review branch and verify the staged paths before publishing.

## References

- [Beckhoff TwinCAT project files and source control](https://infosys.beckhoff.com/content/1033/tc3_sourcecontrol/406303499.html)
- [Beckhoff TwinCAT HMI publishing](https://infosys.beckhoff.com/content/1033/te2000_tc3_hmi_engineering/2669768203.html)
- [ISO 10007 configuration management guidelines](https://committee.iso.org/sites/tc176/home/projects/published/iso-10007-2017.html)
