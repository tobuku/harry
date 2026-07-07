# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Static HTML/CSS single-page website for **H Drywall LLC**, a drywall contractor in Honolulu, Hawaii. This is a local working copy; the production files are uploaded manually to a separate GitHub Pages repo at `hdrywallmarketing-star/hdllc`.

- **Live URL**: https://hdrywallmarketing-star.github.io/hdllc/ (will become hdrywallllc.com once DNS is pointed)
- **Original site**: hdrywallllc.com (Wix) -- this repo is a static HTML clone of that site

## Architecture

Single `index.html` with all CSS inlined in a `<style>` block. No build tools, no JavaScript frameworks, no external CSS files. Google Fonts loaded via CDN (Playfair Display, Open Sans).

### Page Sections (in order)
Header (fixed nav) > Hero Image (Diamond Head) > Hero CTA > Problems > Solutions (blue bg, light card) > About > Services (5-card grid) > Service Categories (3 image cards) > Detailed Services List > Values (3 columns) > Testimonials (navy bg, 2-col grid) > Contact (form + info) > Footer

### Contact Form
Uses Formspree endpoint: `https://formspree.io/f/mjgqzrql`

### Images
All in `images/` folder. Key files:
- `H Drywall logo.png` -- header logo
- `diamond head with buildings_edited.jpg` -- hero background
- `mom-harry.jpg` -- residential category card (copy of `Mom & Harry.jpg` without special chars)
- `Crew.jpg` -- commercial category card
- `drywall contractor.jpg` -- new construction card + problems section bg

### Domain Setup
CNAME file points to `hdrywallllc.com`. GitHub Pages DNS requires A records (185.199.108-111.153) and a www CNAME to `hdrywallmarketing-star.github.io`.

## Deployment

This repo is NOT the production deploy target. Files must be manually uploaded to the `hdrywallmarketing-star/hdllc` repo via the GitHub web interface (no CLI push access to that account).
