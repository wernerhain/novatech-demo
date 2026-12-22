# NovaTech Website Architecture

This document describes how the NovaTech Solutions website is built: its pages, stylesheets, JavaScript modules, and tests.

Related documents: [README](../README.md) (setup), [API specification](api-spec.md) (planned backend), [design specification](figma-spec.md).

## Overview

NovaTech is a static website built with HyperText Markup Language (HTML5), Cascading Style Sheets (CSS3), and vanilla JavaScript using ECMAScript (ES) modules. It has no framework, no build step, and no backend.

```
src/
├── pages/        # One HTML file per page
├── css/          # variables.css, base.css, components.css
│   └── pages/    # One stylesheet per page
└── js/           # ES modules
tests/
├── e2e/          # Playwright end-to-end (E2E) tests
└── unit/         # Node.js unit tests
```

Start the local server from the project root:

```bash
npm install
npm run dev     # serves src/ on http://localhost:3000
```

Then open <http://localhost:3000/pages/index.html>. The server may redirect to the URL without `.html`.

Pages reference assets with root-relative paths such as `/css/base.css` and `/js/navigation.js`. The web server must therefore use `src/` as its root. Opening the HTML files directly from disk does not work.

## Pages

Every page loads `variables.css`, `base.css`, and `components.css` in that order, followed by its own stylesheet. Every page also loads `navigation.js`.

| Page (`src/pages/`) | Purpose | Page stylesheet (`src/css/pages/`) | Additional script (`src/js/`) |
|---|---|---|---|
| `index.html` | Home: hero, three feature cards, call to action (CTA) | `home.css` | none |
| `services.html` | Four service descriptions with feature lists, CTA | `services.css` | none |
| `portfolio.html` | Six project cards with category filters, CTA | `portfolio.css` | `portfolio-filters.js` |
| `team.html` | Six team members, four company values, CTA | `team.css` | none |
| `contact.html` | Contact details and contact form | `contact.css` | `contact-form.js` (imports `validation.js`) |

All content is written directly into the HTML. No page loads data at runtime.

### Shared page structure

Each page repeats the same markup. There is no template or include mechanism.

1. Skip link (`.skip-link`) that targets `#main-content`
2. `<header class="header">` with the logo and the main navigation
3. `<main id="main-content">`
4. `<footer class="footer">` with links to Services, Portfolio, Team, and Contact

The navigation marks the current page with the class `nav__link--active` and the attribute `aria-current="page"`. ARIA stands for Accessible Rich Internet Applications.

## CSS architecture

| Layer | File | Content |
|---|---|---|
| 1. Design tokens | `css/variables.css` | CSS custom properties on `:root` |
| 2. Base | `css/base.css` | Reset, element defaults, typography, `.visually-hidden`, `.skip-link`, `.container`, focus outline, section spacing |
| 3. Components | `css/components.css` | Header, navigation, footer, buttons, page hero, CTA, forms |
| 4. Page | `css/pages/*.css` | Styles used by a single page |

### Design tokens

| Group | Naming pattern | Example |
|---|---|---|
| Colors | `--color-{primary,secondary}-{50..900}` | `--color-primary-600` |
| Accent and status colors | `--color-accent-{100,500,700}`, `--color-{success,warning,error}-{100,500,700}` | `--color-error-500` |
| Typography | `--font-family-*`, `--font-size-*`, `--font-weight-*`, `--line-height-*` | `--font-size-lg` |
| Spacing | `--spacing-{1,2,3,4,5,6,8,10,12,16,20}` | `--spacing-4` (1rem) |
| Layout | `--container-max-width`, `--container-padding` | `1200px` |
| Shape and depth | `--radius-*`, `--shadow-*`, `--z-*` | `--radius-lg` |
| Motion | `--transition-{fast,base,slow}` | `--transition-fast` |

### Naming and responsive behavior

- Class names follow Block Element Modifier (BEM): `.block__element--modifier`, for example `.project-card__title` or `.btn--primary`.
- JavaScript toggles state classes with the `is-` prefix: `is-open`, `is-hidden`, `is-invalid`. The portfolio filters also toggle the modifier `filter-btn--active`, and the contact form toggles `form-status--success` and `form-status--error`.
- The stylesheets are written desktop-first: they override desktop styles with `max-width` media queries. The main breakpoint is `768px`. `contact.css` also switches to one column at `900px`.

### Shared components

| Component | Classes |
|---|---|
| Button | `.btn` with `.btn--primary` or `.btn--secondary`; optional `.btn--large`, `.btn--full-width` |
| Page hero | `.page-hero`, `__container`, `__title`, `__subtitle` |
| CTA section | `.cta`, `__container`, `__title`, `__description` |
| Form | `.form-group`, `.form-label`, `.form-input`, `.form-textarea`, `.form-select`, `.form-error`, `.form-status` |

```html
<a href="/pages/contact.html" class="btn btn--primary btn--large">Contact Us</a>
```

## JavaScript modules

`navigation.js`, `portfolio-filters.js`, and `contact-form.js` initialize themselves when a page loads them. Do not call their `init` functions again: each call registers the event listeners another time.

If a required element is missing, each `init` function returns without doing anything.

### `navigation.js`

Controls the mobile menu.

| Export | Parameters | Returns |
|---|---|---|
| `initNavigation()` | none | `void` |

Behavior:

- A click on the toggle button adds or removes `is-open` on the menu and updates `aria-expanded`.
- A click outside the toggle and menu closes the menu.
- The Escape key closes the menu and moves focus to the toggle button.

Expected HTML:

```html
<button class="nav__toggle" aria-expanded="false" aria-controls="nav-menu">...</button>
<ul class="nav__menu" id="nav-menu">...</ul>
```

The module selects by class and uses only the first match of each.

### `portfolio-filters.js`

Shows and hides project cards by category.

| Export | Parameters | Returns |
|---|---|---|
| `initPortfolioFilters()` | none | `void` |

A click on a filter button marks it as active (`filter-btn--active`, `aria-pressed="true"`) and adds `is-hidden` to all cards of other categories. The value `all` shows every card.

Expected HTML:

```html
<div class="portfolio__filters">
  <button class="filter-btn filter-btn--active" data-filter="all" aria-pressed="true">All</button>
  <button class="filter-btn" data-filter="web" aria-pressed="false">Web Apps</button>
</div>
<article class="project-card" data-category="web">...</article>
```

The current categories are `web`, `mobile`, and `cloud`. Each `data-filter` value must match a `data-category` value exactly. The click handler checks the clicked element itself for the class `filter-btn`, so keep the button content plain text. A child element inside a button would swallow the click.

### `validation.js`

Reusable form validation. It has no side effects on import.

| Export | Parameters | Returns |
|---|---|---|
| `validateField(field)` | `field`: input, textarea, or select element | `{ isValid: boolean, message: string }` |
| `validateForm(form)` | `form`: `HTMLFormElement` | `{ isValid: boolean, errors: Array<{ field: string, message: string }> }` |
| `isValidEmail(email)` | `email`: string | `boolean` |
| `isValidPhone(phone)` | `phone`: string | `boolean` |

`validateField` trims the value, applies the first failing rule below, and updates the page: it toggles `is-invalid` on the field and writes the message into the element with the ID `<field id>-error`, if that element exists.

| Order | Rule | Applies when | Message |
|---|---|---|---|
| 1 | Required | field has `required` and is empty | `This field is required` |
| 2 | Email | `type="email"` | `Please enter a valid email address` |
| 3 | Phone | `type="tel"`: at least 10 characters from digits, spaces, `-`, `+`, `(`, `)` | `Please enter a valid phone number` |
| 4 | Minimum length | `minlength` is set | `Please enter at least N characters` |
| 5 | Maximum length | `maxlength` is set | `Please enter no more than N characters` |

The `pattern` attribute is read but not checked.

`validateForm` validates every input, textarea, and select that is required or has a value. The `field` property of an error holds the field's `name`, or its `id` if it has no name.

`isValidEmail` and `isValidPhone` test the string as given, without trimming. No page currently uses them.

Expected HTML:

```html
<input type="email" id="email" name="email" class="form-input" required
       aria-describedby="email-error">
<span class="form-error" id="email-error" role="alert" aria-live="polite"></span>
```

### `contact-form.js`

Connects `validation.js` to the contact form.

| Export | Parameters | Returns |
|---|---|---|
| `initContactForm()` | none | `void` |

Expected HTML: a form with `id="contact-form"` that contains a `button[type="submit"]`, and a status element with `id="form-status"`. The form uses `novalidate`, so the browser's built-in validation messages stay off.

## Contact form flow

### Fields

| Field (`id` and `name`) | Element | Constraints |
|---|---|---|
| `name` | text input | required, at least 2 characters |
| `email` | email input | required, email format |
| `company` | text input | optional |
| `service` | select | optional; values `development`, `cloud`, `consulting`, `data`, `other` |
| `message` | textarea | required, at least 10 characters |

### Steps

1. **Input.** Nothing is validated while the user types.
2. **Leaving a field (blur).** Inputs and textareas are validated if they are required or not empty. The select has no blur handler.
3. **Submit.** The module cancels the browser's default submission, clears the status message, and calls `validateForm`.
4. **Invalid.** Error messages appear next to the fields, and focus moves to the first invalid field. The process stops.
5. **Valid.** The button is disabled and reads `Sending...`.
6. **Simulated sending.** The module waits 1.5 seconds. **It sends no request and stores no data.**
7. **Result.** The status shows `Thank you! Your message has been sent. We'll get back to you soon.`, the form resets, and the button returns to its original state.

The code also defines an error message (`Sorry, there was an error sending your message. Please try again.`). The current simulation cannot fail, so users never see it.

### Differences from the API specification

[api-spec.md](api-spec.md) describes a planned Application Programming Interface (API) and states that the website currently uses client-side simulation.

| Topic | Specification | Implementation |
|---|---|---|
| Request | `POST /contact` with a JSON (JavaScript Object Notation) body | No request |
| Success | `201 Created` with `id`, `status`, `message` | Fixed success text after a delay |
| Success text | `Thank you for your message. We'll be in touch soon.` | `Thank you! Your message has been sent. We'll get back to you soon.` |
| Validation errors | `400` with a `details` array per field | Client-side validation only |
| Rate limit and server errors | `429`, `500` | Not handled |

The portfolio page likewise does not call `GET /projects`. Its six projects are written into the HTML.

A real backend integration would replace the delay in `handleSubmit`, check the response status, map `details` entries to the field error elements, and validate all input again on the server.

## Tests

| Command | Runs |
|---|---|
| `npm run test` | Unit tests, then E2E tests |
| `npm run test:unit` | `tests/unit/**/*.test.js` with the Node.js test runner |
| `npm run test:e2e` | Playwright tests in `tests/e2e/` |
| `npm run test:e2e:ui` | Playwright in interactive mode |

The `test:unit` script puts the file pattern in single quotes. Depending on your operating system and Node.js version, the runner may not find the file. In that case, run it directly. `npm run test` stops if the unit step fails, so run the E2E tests separately as well.

```bash
node --test tests/unit/validation.test.js
```

Before the first E2E run, install the Playwright browsers:

```bash
npx playwright install
```

Playwright starts `npm run dev` itself. Outside continuous integration (CI), it reuses a server that already runs on port 3000. It writes an HTML report.

### Unit tests

`validation.test.js` checks the email and phone patterns, empty-value detection after trimming, and minimum length comparison.

**The file does not import `validation.js`.** It tests its own copies of the logic. A change or bug in the module does not make these tests fail.

### E2E tests

| File | Covers |
|---|---|
| `contact-form.spec.js` | Form is visible; empty required fields are marked invalid; invalid email shows an error; valid submission shows the success message; form clears afterwards |
| `navigation.spec.js` | Main navigation links; navigation to Services and Contact; active link on the home page; mobile toggle is visible and opens and closes the menu |

Not covered: portfolio filters, closing the menu by Escape or outside click, the team page, and automated accessibility checks.

## How to add a page

1. Copy an existing page, for example `services.html`, to `src/pages/about.html`.
2. Update `<title>`, the meta description, and the content of `<main>`.
3. Create `src/css/pages/about.css` and link it after `components.css`.
4. Add the navigation entry to **every** page, including the new one:
   ```html
   <li class="nav__item"><a href="/pages/about.html" class="nav__link">About</a></li>
   ```
5. On the new page only, add `nav__link--active` and `aria-current="page"` to that link.
6. Add a footer link on every page if the page belongs there.
7. Keep the page under 200 lines and add an E2E test in `tests/e2e/`.

## How to add a component

1. Decide where the styles belong: `components.css` for reuse across pages, `css/pages/<page>.css` for a single page.
2. Name classes with BEM and use tokens from `variables.css`. Check that a token exists before you use it.
   ```css
   .notice {
     padding: var(--spacing-4);
     border-radius: var(--radius-lg);
     background: var(--color-primary-50);
   }

   .notice__title {
     font-size: var(--font-size-xl);
   }
   ```
3. Use semantic HTML and add ARIA attributes where needed.
4. If the component needs behavior, create `src/js/<name>.js`:
   ```js
   /**
    * Initialize notices
    */
   export function initNotice() {
     const notice = document.querySelector('.notice');

     if (!notice) {
       return;
     }

     // Add event listeners here
   }

   initNotice();
   ```
5. Load it on the pages that need it with `<script type="module" src="/js/<name>.js"></script>`. Module scripts run after the HTML is parsed.
6. Run `npm run lint` and `npm run test`.
