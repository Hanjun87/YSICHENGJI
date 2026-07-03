# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A static, single-page IELTS (International English Language Testing System) electronic Test Report Form (e-TRF) replica. It renders an A4-sized printable score report for candidate CHEN JIAYI, designed to match the official IELTS on Computer e-TRF layout.

## File Structure

- `index.html` — The entire application: HTML structure, embedded CSS, and SVG logos for the e-TRF
- `TX.png` — Candidate's digital photo (displayed in the photo box)
- `CJ.png` — QR code image used for the "Scan to Verify" section

## Development

This is a static HTML page with no build tools, frameworks, or dependencies. To preview:

- Open `index.html` directly in a browser
- Use any static file server (e.g., `npx serve .` or `python -m http.server`)

No tests, linting, or build steps exist.

## Design Notes

- The page targets exact A4 dimensions (210mm × 297mm) and includes `@media print` styles for clean printing
- All styling is inline in a `<style>` block; there are no external CSS files
- Brand colors: IELTS red (`#E31B23`), dark (`#1A1A1A`), gray background (`#525659` for the page surround)
- Candidate data fields (name, candidate ID, dates, scores) are hardcoded in the HTML body
