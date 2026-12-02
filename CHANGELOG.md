# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.0] - 2026-12-02

### Added

- Minimalist, terminal-style personal webpage in a single self-contained HTML file (HTML, CSS and vanilla JS, no dependencies).
- ASCII decoration: framed `T S U N E Y O` logo, project tree with box-drawing characters and block-character skill bars.
- Sections for about, projects, stack and contact.
- Light and dark themes that follow the system preference, plus a manual `[ theme ]` toggle.
- Responsive monospace layout with safe-area support for phones.
- Animations:
  - `whoami` command typed out on load, with a blinking cursor.
  - Prompt that cycles through `whoami`, `cat motto.txt`, `uptime` and `date`.
  - Staggered fade-in of sections.
  - Logo "decode" effect (random glyphs resolving into letters), replayable on hover or tap.
  - Stack bars that fill when scrolled into view.
  - Project tree that prints line by line when scrolled into view.
  - Faint ASCII rain on a canvas behind the content.
  - Live clock in the top bar.
- Reduced-motion support: animations are skipped when `prefers-reduced-motion` is set.
