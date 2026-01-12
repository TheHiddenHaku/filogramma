# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Filogramma is an Italian artisanal fashion brand website showcasing custom-designed women's clothing. Built on Bootstrap 3 "Business Casual" theme, it features dress collections and "Salotti Sartoriali" (tailored salon events).

## Development

**No build system.** This is a static PHP website using server-side includes. Run directly on any PHP-enabled web server (Apache, nginx with php-fpm, or `php -S localhost:8000`).

## Architecture

### Template Pattern

Every page follows this structure:
```
<?php include("headerVariant.php"); ?>
<!-- page content -->
<?php include("footer.php"); ?>
```

Header variants:
- `header.php` - Base header (used by dress pages)
- `headerHome.php` - Homepage
- `headerAbout.php` - About/idea page
- `headerClothes.php` - Clothes listing
- `headerContact.php` - Contact page

### Page Types

- **Main pages**: `index.php`, `idea.php`, `abiti.php`, `contatti.php`, `salotti-sartoriali.php`
- **Dress pages**: 8 individual pages (rebecca.php, carlotta.php, sandra.php, amelia.php, india.php, susanna.php, sara.php, mariarosa.php) - each with navigation button group to other dresses

### Image Organization

Images in `img/` with subdirectories per dress (e.g., `img/rebecca/rebecca-01.png`). Lightbox used for galleries.

## Tech Stack

- PHP (includes only, no dynamic logic)
- Bootstrap 3.x
- jQuery + Lightbox Plus jQuery
- Custom CSS in `css/filogramma.css`
- Google Fonts: Open Sans, Josefin Slab, Handlee

## Key Files

- `css/filogramma.css` - All custom styling and responsive breakpoints
- `footer.php` - Includes jQuery, Bootstrap JS, Lightbox, and carousel initialization
- Individual header files define navigation with hardcoded links
