# CLAUDE.md - Repository Guide for AI Assistants

## Repository Overview

This is a **document archive repository** containing environmental and climate change policy PDFs from multiple countries and international organizations. There is no application source code, build system, or CI/CD pipeline.

## Repository Structure

- **Root directory**: ~38 PDF documents (no subdirectories)
- **Total size**: ~349 MB
- **No source code**, dependencies, or configuration beyond Git

## Document Categories

### By Region
- **Bangladesh**: Climate initiatives, environmental profiles, infrastructure reports
- **India**: Biennial update reports, cooperation frameworks, climate action plans (NCAP, NDC)
- **Brazil**: Climate finance, sustainable agriculture, evaluation plans
- **Armenia**: Cooperation frameworks, monitoring progress, innovation reviews
- **Hungary**: CAP strategic plan (Hungarian language)

### By Topic
- Climate cooperation frameworks and strategic plans
- National climate action plans and NDC roadmaps
- Monitoring, evaluation, and progress reports
- Climate finance and investment analyses
- Environmental policy analyses and migration impacts

## Git Conventions

- **Default branch**: `main`
- Commits are file uploads with descriptive messages
- No branch protection rules or CI checks

## Working with This Repository

- **No build steps** are needed
- **No tests** to run
- **No linting or formatting** configured
- When adding documents, use descriptive filenames that indicate country/topic
- Be mindful of large file sizes when committing PDFs

## Notes for AI Assistants

- This is a document-only repo; do not attempt to run build/test/lint commands
- PDF files can be read using the Read tool to inspect contents
- When referencing documents, use the full filename for clarity
- File names may contain spaces, Unicode characters, and special punctuation - always quote paths
