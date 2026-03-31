---
description: Scan and optimize docs for SEO — meta tags, readability, keywords, broken links.
argument-hint: [path-or-options]
---

Run the SEO auditor on documentation files. Target path: `$ARGUMENTS` (default: all docs/ and root README.md).

If `$ARGUMENTS` is `--report-only`, scan without making changes.

## Phase 1: Discovery

Find all target markdown files and extract current state: title, description, headings, word count, link count.

## Phase 2: Meta Tags

For each file with YAML frontmatter:
- **Title**: Must be 50-60 characters, contain a primary keyword, be unique across pages
- **Description**: Must be 120-160 characters, contain primary keyword, be unique

## Phase 3: Content Quality

- **Heading structure**: One H1 per page, no skipped levels, keywords in headings
- **Readability**: Flag overly complex sentences and paragraphs
- **AI cliches**: Flag overused phrases like "delve", "leverage", "it's important to note", "comprehensive"

## Phase 4: Keywords

Check each page has its primary keyword in: title, description, H1, first paragraph, at least one H2. Keyword density: 1-2% for primary. Flag if > 3%.

## Phase 5: Links

Verify all internal `[text](url)` targets exist. Fix broken links. Find orphan pages not linked from navigation.

## Phase 6: Report

Present summary: pages scanned, issues found, auto-fixes applied, manual review items.
