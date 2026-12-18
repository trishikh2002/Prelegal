# Prelegal

A repository to record and organize legal documents.

## Overview

Prelegal is a central, version-controlled place to keep legal documents.
Storing them in Git means every change is tracked, so you can see who changed
what, when and why, and go back to any earlier version.

It is meant for anyone who needs to keep track of legal documents over time and
wants a clear, reviewable history of their changes.

## Features

**Current**
- A Git repository that tracks the full history of each document
- Changes are made through pull requests, so they can be reviewed

**Planned**
- A standard folder layout and file naming convention
- Templates for common document types
- Tools to search and index recorded documents

## Repository structure

The repository currently contains:

```
Prelegal/
├── LICENSE      # MIT License
└── README.md    # This file
```

Proposed layout as documents are added:

```
Prelegal/
├── documents/   # Recorded legal documents, grouped by category
├── templates/   # Reusable document templates
├── LICENSE
└── README.md
```

## Getting started

### Prerequisites
- [Git](https://git-scm.com/)

### Setup
```bash
git clone https://github.com/trishikh2002/Prelegal.git
cd Prelegal
```

## Usage

To record a new document or update an existing one:

1. Create a branch: `git checkout -b add/<short-description>`
2. Add or edit the document in the matching folder
3. Commit with a clear message, e.g. `Add NDA template`
4. Push the branch and open a pull request for review

## Contributing

Contributions are welcome. Please:

- Open an issue first to discuss large changes
- Use one pull request per document or related change
- Use clear, descriptive file names (e.g. `lowercase-with-hyphens.md`)
- Don't commit confidential or personally identifying information

## Disclaimer

The contents of this repository are for record-keeping and informational
purposes only and **do not constitute legal advice**. Consult a qualified legal
professional for advice about your situation.

## License

This project is licensed under the [MIT License](LICENSE).
