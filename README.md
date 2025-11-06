# Humanize-audit
##Humanize-audit — Linked In/blog Content Humanization Audit

A small open-source toolkit that scans text files (Markdown, plain text, CSV, JSON) and generates a humanization report for LinkedIn posts, blog articles, and other content.


It detects issues that make writing robotic/boring/over-optimized for SEO and suggests concrete fixes.

Features

Read files or directories and extract content (supports .md, .txt, .html, .csv, .json).

Heuristics for: passive voice, readability (Flesch), sentence length, filler words, marketing buzzwords, over-optimization signs, missing personalization, weak/absent CTA, excessive jargon, emoji usage.

Outputs: JSON report, pretty HTML report, and a short rewrite suggestion per flagged item.

Configurable rules (rules.yml) so maintainers and contributors can extend checks.
