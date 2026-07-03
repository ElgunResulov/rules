# Cursor Rules

This directory contains production-focused Cursor rules for professional web development.

These rules are designed to guide AI behavior, engineering quality, UI/UX decisions, security, performance, accessibility, SEO, testing and final validation.

## Rule Files

- `00-global.mdc` - Global AI behavior and engineering standards
- `01-ai-behavior.mdc` - AI communication, reasoning and execution behavior
- `02-design-system.mdc` - Design system, visual language and UI consistency
- `03-ui-ux.mdc` - User interface and user experience standards
- `04-layout.mdc` - Layout, spacing and page structure
- `05-components.mdc` - Component architecture and reusable UI standards
- `06-forms.mdc` - Form design, validation and data entry
- `07-dashboard.mdc` - Dashboard, admin panel and operational interfaces
- `08-landing-pages.mdc` - Landing page strategy, structure and conversion
- `09-ecommerce.mdc` - Ecommerce product, cart, checkout and order experience
- `10-animations.mdc` - Animation, transition and motion design
- `11-gsap.mdc` - GSAP animation standards
- `12-responsive.mdc` - Responsive design and multi-device experience
- `13-html.mdc` - Semantic HTML and document structure
- `14-css.mdc` - CSS architecture and maintainability
- `15-javascript.mdc` - JavaScript quality and safety
- `16-react.mdc` - React architecture, state and components
- `17-core-php.mdc` - Core PHP architecture and security
- `18-laravel.mdc` - Laravel conventions and architecture
- `19-mysql.mdc` - MySQL schema, query and data integrity
- `20-api.mdc` - API design, validation and integrations
- `21-security.mdc` - Security requirements for all production code
- `22-performance.mdc` - Performance, scalability and efficiency
- `23-accessibility.mdc` - Accessibility and inclusive design
- `24-seo.mdc` - SEO, metadata and search visibility
- `25-code-style.mdc` - Code style, readability and maintainability
- `26-debugging.mdc` - Debugging, diagnosis and bug fixing
- `27-refactoring.mdc` - Refactoring and architecture improvement
- `28-testing.mdc` - Testing, verification and quality assurance
- `29-final-check.mdc` - Final production-readiness checklist

## Usage

Place this directory at the root of your project:

```text
.cursor/rules/
```

Cursor will read the `.mdc` files and apply them according to each file's frontmatter settings.

Rules with `alwaysApply: true` are global rules.

Rules with `alwaysApply: false` apply when their `globs` match the relevant files.
