# Design System Specification (DSS)

**Project Name:** [Project Name]
**Version:** 1.0
**Date:** [DD/MM/YYYY]
**Prepared By:** [Name]
**Status:** Draft / In Review / Approved

---

## 1. Introduction

### 1.1 Purpose

> What is this document for? Who should read it?

This DSS defines the visual language, components, and interaction patterns for [Project Name]. It exists so designers, developers, and reviewers have one source of truth for how the product looks, feels, and behaves. It is intended for designers, frontend developers, mobile developers, and QA.

### 1.2 Scope

> What does this design system cover? What does it not cover?

**In Scope:**

- [e.g. All visual decisions for web, mobile, and desktop versions of this product]
- [e.g. Component library, design tokens, interaction patterns]
- [e.g. Voice & tone for in-product copy]

**Out of Scope:**

- [e.g. Marketing site styling]
- [e.g. Print materials and offline brand assets]
- [e.g. Third-party embedded widgets that must follow vendor styling]

### 1.3 Relationship to Master Design System

> Is this project inheriting from a company-wide design system, or defining its own?

- [ ] This project **inherits** from the [e.g. FooBar Master Design System v1.0]. Only project-specific deviations are documented here.
- [ ] This project **defines** its own design system. All sections below are authoritative.

### 1.4 Definitions & Abbreviations

| Term         | Definition                                                                 |
| ------------ | -------------------------------------------------------------------------- |
| Design Token | A named design value (color, spacing, font size) used across all platforms |
| Component    | A reusable UI element (button, input, card)                                |
| Pattern      | A reusable composition of components solving a recurring UX problem        |
|              |                                                                            |

---

## 2. Brand Foundations

### 2.1 Brand Personality

> In 3–5 adjectives, how should this product feel to use?

[e.g. Trustworthy, efficient, modern, approachable, no-nonsense]

### 2.2 Design Principles

> 3–5 principles that guide every design decision. When in doubt, defer to these.

| #   | Principle                              | What It Means In Practice                                                       |
| --- | -------------------------------------- | ------------------------------------------------------------------------------- |
| 1   | [e.g. Clarity over cleverness]         | [e.g. Plain language, predictable layouts, no surprise interactions]            |
| 2   | [e.g. Consistent across platforms]     | [e.g. A button on web, mobile, and desktop should feel like the same button]    |
| 3   | [e.g. Performance is a design feature] | [e.g. No animation longer than 300ms, skeleton loaders for anything over 500ms] |
| 4   |                                        |                                                                                 |
| 5   |                                        |                                                                                 |

---

## 3. Design Tokens

> Tokens are the atoms of the design system. Every visual property in every component must reference a token. Hardcoded values are not allowed.

### 3.1 Color

#### Brand Colors

| Token                   | Hex       | Usage                                |
| ----------------------- | --------- | ------------------------------------ |
| `color.brand.primary`   | [#XXXXXX] | Primary actions, links, brand accent |
| `color.brand.secondary` | [#XXXXXX] | Secondary actions, accents           |

#### Neutral Palette

| Token               | Hex       | Usage                         |
| ------------------- | --------- | ----------------------------- |
| `color.neutral.50`  | [#XXXXXX] | Page background               |
| `color.neutral.100` | [#XXXXXX] | Card background, subtle fills |
| `color.neutral.200` | [#XXXXXX] | Borders, dividers             |
| `color.neutral.500` | [#XXXXXX] | Muted text, placeholders      |
| `color.neutral.700` | [#XXXXXX] | Body text                     |
| `color.neutral.900` | [#XXXXXX] | Headings, high-emphasis text  |

#### Semantic Colors

| Token           | Hex       | Usage                         |
| --------------- | --------- | ----------------------------- |
| `color.success` | [#XXXXXX] | Success states, confirmations |
| `color.warning` | [#XXXXXX] | Warnings, caution states      |
| `color.error`   | [#XXXXXX] | Errors, destructive actions   |
| `color.info`    | [#XXXXXX] | Informational messages        |

#### Color Rules

- All text/background combinations must meet WCAG AA contrast ratio (4.5:1 for body text, 3:1 for large text)
- Never use color alone to convey meaning — always pair with icon or text
- Dark mode tokens must be defined for every light mode token (see Section 3.1.5 if applicable)

### 3.2 Typography

#### Font Families

| Token                 | Value                            | Usage               |
| --------------------- | -------------------------------- | ------------------- |
| `font.family.display` | [e.g. Inter, sans-serif]         | Headings            |
| `font.family.body`    | [e.g. Inter, sans-serif]         | Body, UI elements   |
| `font.family.mono`    | [e.g. JetBrains Mono, monospace] | Code, IDs, numerics |

#### Type Scale

| Token             | Size | Line Height | Weight | Usage             |
| ----------------- | ---- | ----------- | ------ | ----------------- |
| `text.display.lg` | 48px | 56px        | 700    | Hero headings     |
| `text.heading.h1` | 32px | 40px        | 700    | Page titles       |
| `text.heading.h2` | 24px | 32px        | 600    | Section titles    |
| `text.heading.h3` | 20px | 28px        | 600    | Subsection titles |
| `text.body.lg`    | 16px | 24px        | 400    | Default body text |
| `text.body.md`    | 14px | 20px        | 400    | Secondary body    |
| `text.body.sm`    | 12px | 16px        | 400    | Captions, labels  |

### 3.3 Spacing & Sizing

> Base unit: 4px. All spacing must be a multiple of the base unit.

| Token       | Value | Usage                        |
| ----------- | ----- | ---------------------------- |
| `space.xs`  | 4px   | Tight grouping (icon + text) |
| `space.sm`  | 8px   | Related elements             |
| `space.md`  | 16px  | Default component padding    |
| `space.lg`  | 24px  | Between component groups     |
| `space.xl`  | 32px  | Section separation           |
| `space.2xl` | 48px  | Major page sections          |
| `space.3xl` | 64px  | Page-level breathing room    |

### 3.4 Border Radius

| Token         | Value  | Usage                       |
| ------------- | ------ | --------------------------- |
| `radius.none` | 0      | Tables, full-bleed elements |
| `radius.sm`   | 4px    | Inputs, small elements      |
| `radius.md`   | 8px    | Buttons, cards              |
| `radius.lg`   | 12px   | Modals, large containers    |
| `radius.full` | 9999px | Pills, avatars              |

### 3.5 Elevation & Shadows

| Token         | Value                              | Usage                   |
| ------------- | ---------------------------------- | ----------------------- |
| `shadow.none` | none                               | Flat elements           |
| `shadow.sm`   | [e.g. 0 1px 2px rgba(0,0,0,0.05)]  | Cards, subtle elevation |
| `shadow.md`   | [e.g. 0 4px 6px rgba(0,0,0,0.1)]   | Dropdowns, popovers     |
| `shadow.lg`   | [e.g. 0 10px 15px rgba(0,0,0,0.1)] | Modals, dialogs         |

### 3.6 Motion & Animation

| Token                    | Value                          | Usage                            |
| ------------------------ | ------------------------------ | -------------------------------- |
| `motion.duration.fast`   | 150ms                          | Hover, focus, small UI feedback  |
| `motion.duration.normal` | 250ms                          | Default for most transitions     |
| `motion.duration.slow`   | 400ms                          | Page transitions, complex motion |
| `motion.easing.standard` | `cubic-bezier(0.4, 0, 0.2, 1)` | Default easing                   |
| `motion.easing.enter`    | `cubic-bezier(0, 0, 0.2, 1)`   | Element entering                 |
| `motion.easing.exit`     | `cubic-bezier(0.4, 0, 1, 1)`   | Element leaving                  |

#### Motion Rules

- Respect `prefers-reduced-motion` — disable non-essential animation when set
- Never animate longer than 400ms for UI feedback
- Use easing, never linear, except for loading indicators

---

## 4. Layout & Grid

### 4.1 Breakpoints

| Token        | Width  | Target Devices |
| ------------ | ------ | -------------- |
| `screen.sm`  | 640px  | Large phones   |
| `screen.md`  | 768px  | Tablets        |
| `screen.lg`  | 1024px | Small laptops  |
| `screen.xl`  | 1280px | Desktops       |
| `screen.2xl` | 1536px | Large desktops |

### 4.2 Container & Grid

- Maximum content width: [e.g. 1280px]
- Grid: [e.g. 12-column with 24px gutters on desktop, 4-column with 16px gutters on mobile]
- Page horizontal padding: [e.g. 16px mobile, 24px tablet, 32px desktop]

---

## 5. Iconography

### 5.1 Icon Library

- **Library:** [e.g. Lucide / Heroicons / Material Symbols]
- **Style:** [e.g. Outline, 1.5px stroke, 24px default]
- **Source:** [Link to library or internal icon set]

### 5.2 Icon Sizing

| Token     | Size | Usage                            |
| --------- | ---- | -------------------------------- |
| `icon.sm` | 16px | Inline with body text            |
| `icon.md` | 20px | Default UI icons                 |
| `icon.lg` | 24px | Buttons, navigation              |
| `icon.xl` | 32px | Empty states, feature highlights |

### 5.3 Icon Rules

- Use one icon library across the entire product — do not mix styles
- Icons must use `currentColor` so they inherit text color
- Decorative icons must have `aria-hidden="true"`
- Icons that convey meaning must have an accessible label

---

## 6. Imagery & Illustration

### 6.1 Photography

- **Style:** [e.g. Natural lighting, real workplaces, no stock-photo cliches]
- **Treatment:** [e.g. No heavy filters, slight desaturation, brand color accent allowed]
- **Aspect Ratios:** [e.g. 16:9 for hero, 1:1 for avatars, 4:3 for cards]

### 6.2 Illustration

- **Style:** [e.g. Geometric, flat, two-tone using brand primary + neutral]
- **Usage:** [e.g. Empty states, onboarding, error pages]
- **Do Not:** [e.g. Mix illustration styles, use 3D renders, use generic stock illustrations]

---

## 7. Component Library

> Each component must be defined with: anatomy, variants, sizes, states, and usage rules. Reference the implementation location for each platform in Section 11.

### 7.1 Buttons

**Variants:** Primary / Secondary / Ghost / Destructive
**Sizes:** sm (32px) / md (40px) / lg (48px)
**States:** Default / Hover / Active / Focus / Disabled / Loading

**Rules:**

- One primary button per view (the main action)
- Destructive actions must require confirmation
- Loading state must replace the label with a spinner — never both

### 7.2 Inputs

**Types:** Text / Textarea / Select / Checkbox / Radio / Toggle / Date
**Sizes:** sm / md (default) / lg
**States:** Default / Focus / Filled / Disabled / Error / Success

**Anatomy:** Label / Input / Helper text / Error message

**Rules:**

- Every input must have a visible label (placeholder is not a label)
- Error messages appear below the input, prefixed with an error icon
- Required fields marked with `*` next to the label

### 7.3 Cards

**Variants:** Default / Bordered / Elevated
**Padding:** `space.md` default, `space.lg` for prominent cards
**Anatomy:** Optional header / Body / Optional footer

### 7.4 Alerts & Toasts

**Variants:** Info / Success / Warning / Error
**Toast position:** [e.g. Top-right on desktop, top-center on mobile]
**Duration:** [e.g. 4 seconds default, errors stay until dismissed]

### 7.5 Modals & Dialogs

**Variants:** Standard / Confirmation / Full-screen (mobile only)
**Max width:** [e.g. 480px for standard, 640px for forms]
**Anatomy:** Header (title + close) / Body / Footer (actions, right-aligned)

**Rules:**

- Confirmation modals must use destructive button variant for destructive actions
- Modals must trap focus and close on Escape key
- Background must be dimmed with a 50% black overlay

### 7.6 Navigation

**Variants:** Top nav / Side nav / Tabs / Breadcrumbs
**Active state:** [e.g. Brand primary background, white text]

### 7.7 Tables

**Anatomy:** Header / Rows / Footer (pagination)
**Row height:** [e.g. 48px default]
**Rules:**

- Numeric columns right-aligned
- Sortable columns indicated with arrow icon
- Empty state replaces the entire table when no data

### 7.8 [Add additional components as needed]

---

## 8. UI Patterns

> Patterns are how components combine to solve recurring problems. Defining these prevents every developer from inventing their own version.

### 8.1 Empty States

**Anatomy:** Illustration / Heading / Description / Primary action

**Rules:**

- Every list, table, and dashboard must have a designed empty state
- Empty states must explain what the user can do, not just that there's nothing there

### 8.2 Loading States

| Pattern       | When to Use                               |
| ------------- | ----------------------------------------- |
| Spinner       | Action under 2 seconds, blocking          |
| Skeleton      | Page or section load, > 500ms             |
| Progress bar  | Determinate operations (uploads, exports) |
| Optimistic UI | User actions that almost always succeed   |

### 8.3 Error States

| Pattern      | When to Use                              |
| ------------ | ---------------------------------------- |
| Inline error | Form field validation                    |
| Toast        | Action failed, user can retry            |
| Error page   | Page-level failure (404, 500)            |
| Modal        | Critical errors requiring acknowledgment |

### 8.4 Form Patterns

- Single-column layouts for forms with > 3 fields
- Group related fields with section headings
- Submit button bottom-right, cancel/back to its left
- Validation triggers on blur, not on every keystroke
- Submitting state must disable the button and show loading indicator

### 8.5 Confirmation Patterns

- Destructive actions: confirmation modal with explicit action verb on the button (e.g. "Delete user", not "Confirm")
- Reversible actions: toast with "Undo" action instead of upfront confirmation
- Dangerous bulk actions: type-to-confirm

### 8.6 [Add additional patterns as needed]

---

## 9. Voice & Tone

### 9.1 Writing Principles

| Principle                    | Example                                                  |
| ---------------------------- | -------------------------------------------------------- |
| Use plain language           | "Save changes" not "Persist modifications"               |
| Active voice                 | "Update your profile" not "Your profile can be updated"  |
| Be specific, not vague       | "Email is required" not "Please fill in this field"      |
| No jargon unless user-facing | Avoid "endpoint", "payload", "token" in user-facing copy |

### 9.2 Microcopy Standards

| Element             | Pattern                    | Example                                             |
| ------------------- | -------------------------- | --------------------------------------------------- |
| Button labels       | Verb + Noun, sentence case | "Create request"                                    |
| Page titles         | Noun phrase, sentence case | "Purchase requests"                                 |
| Empty state heading | Concrete, not generic      | "No requests yet"                                   |
| Error messages      | What happened + How to fix | "Email already registered. Try logging in instead." |
| Success messages    | Confirm what happened      | "Request submitted"                                 |

### 9.3 Terminology

> Define a consistent vocabulary. Same concept, same word, every time.

| Use         | Don't Use                               |
| ----------- | --------------------------------------- |
| Sign in     | Login, Log in                           |
| Sign out    | Logout, Log out                         |
| Delete      | Remove, Erase, Trash (unless temporary) |
| [Add yours] |                                         |

---

## 10. Accessibility Standards

### 10.1 Compliance Target

- **Standard:** [e.g. WCAG 2.1 Level AA]
- **Testing tools:** [e.g. axe DevTools, Lighthouse, manual keyboard testing]

### 10.2 Requirements

- All interactive elements must be reachable and operable by keyboard
- Focus indicator must be visible and meet 3:1 contrast against adjacent colors
- All images must have meaningful alt text or be marked decorative
- Form inputs must have associated labels
- Color contrast must meet WCAG AA: 4.5:1 for body text, 3:1 for large text and UI components
- No essential information conveyed by color alone
- Page must be navigable with screen reader (tested with [e.g. NVDA, VoiceOver])
- Touch targets must be at least 44x44px on mobile
- Animation must respect `prefers-reduced-motion`

---

## 11. Platform Implementation

> How tokens map to each technology stack. This is the section that prevents drift across platforms.

### 11.1 Web (Laravel + DaisyUI + TailwindCSS)

- **Token source:** `tailwind.config.js` extended with custom theme + DaisyUI theme override
- **Component implementation:** [e.g. Blade components in `resources/views/components/`, Alpine.js for interactivity]
- **Reference repo:** [Link to internal design system package or starter repo]

### 11.2 Mobile (Flutter)

- **Token source:** `lib/theme/tokens.dart` exposing color, typography, spacing as static constants
- **ThemeData:** Built from tokens in `lib/theme/app_theme.dart`
- **Component implementation:** Custom widgets in `lib/widgets/` wrapping Material components

### 11.3 Desktop (Electron)

- **Token source:** Shared CSS variables in `src/renderer/styles/tokens.css`
- **Component implementation:** [e.g. Same Blade-derived components if web-rendered, or React/Vue components if SPA]

### 11.4 Token Mapping Reference

| Token                    | Tailwind / DaisyUI   | Flutter                       | Electron CSS Var    |
| ------------------------ | -------------------- | ----------------------------- | ------------------- |
| `color.brand.primary`    | `bg-primary` / `--p` | `AppColors.primary`           | `--color-primary`   |
| `space.md`               | `p-4`, `gap-4`       | `AppSpacing.md` (16.0)        | `--space-md`        |
| `text.body.lg`           | `text-base`          | `AppTextStyles.bodyLg`        | `--text-body-lg`    |
| `radius.md`              | `rounded-lg`         | `BorderRadius.circular(8)`    | `--radius-md`       |
| `motion.duration.normal` | `duration-250`       | `Duration(milliseconds: 250)` | `--duration-normal` |

---

## 12. Asset Library & Resources

| Resource                | Location                              |
| ----------------------- | ------------------------------------- |
| Figma design files      | [Link]                                |
| Icon library            | [Link to library or internal package] |
| Brand assets (logos)    | [Link to shared drive / repo]         |
| Component code (web)    | [Link to repo or package]             |
| Component code (mobile) | [Link to repo or package]             |
| Typography files        | [Link to font files]                  |

---

## 13. Governance & Contribution

### 13.1 Ownership

| Role                | Name   | Responsibility                                |
| ------------------- | ------ | --------------------------------------------- |
| Design System Owner | [Name] | Final approval on token and component changes |
| Maintainers         | [Name] | Review proposals, update implementation       |

### 13.2 Change Process

1. Proposer opens an issue describing the proposed change and rationale
2. Owner and maintainers review for consistency with existing system
3. If approved, change is implemented across all platform packages simultaneously
4. Version bumped following semver: major for breaking changes, minor for additions, patch for fixes
5. Changelog updated and stakeholders notified

### 13.3 Versioning

- **Current version:** [e.g. 1.0.0]
- **Versioning scheme:** Semantic versioning (major.minor.patch)
- **Breaking change policy:** [e.g. Minimum 1 minor version of deprecation warning before removal]

---

## 14. Approval & Sign-off

| Role                | Name | Signature | Date |
| ------------------- | ---- | --------- | ---- |
| Design System Owner |      |           |      |
| Tech Lead           |      |           |      |
| Product Owner       |      |           |      |
