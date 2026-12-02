# Custom Branch (`custom`) — Rules & Feature Inventory

This branch is a fork of upstream **django-unfold** with personal customizations by
Ciaran Sanders on top of `main`. When merging/rebasing `main` into `custom`, the
features below MUST be preserved. All are unique to `custom` and not in `main`.

Diff baseline: `git diff main...custom` (or `git diff main custom` right after a merge).

Last synced with upstream: **2026-12-01**, upstream `0.111.0` (commit `51528391`).

## 0. Consumer: `~/thermaline` (Bigfoot ERP)

Thermaline is the **only** project using this fork and is tightly coupled to it.

- It pins the fork in `~/thermaline/pyproject.toml`:
  `django-unfold = { git = "https://github.com/CiaranSanders/django-unfold.git", branch = "custom" }`.
  `poetry.lock` pins an exact commit, so pushing `custom` changes nothing in thermaline
  until its lock is updated (`poetry update django-unfold`, run in thermaline).
- Thermaline runs **Python 3.12** (`requires-python = "~=3.12"`). See the watch-list item
  on `requires-python` below.
- Thermaline **shadows** these unfold templates from its own `templates/` dir (its
  `DIRS` win over app templates), so upstream changes to them do NOT reach thermaline:
  `unfold/helpers/edit_inline/stacked_title.html` (full copy),
  `unfold/helpers/messages.html` (full copy), `unfold/helpers/welcomemsg.html` (full
  copy), `admin/index.html` (full copy), plus thin `{% extends %}` wrappers of
  `admin/base.html`, `admin/delete_confirmation.html`, `unfold/layouts/base.html` and
  `unfold/layouts/base_simple.html`. When upstream renames a context variable or option
  used by one of the full copies, thermaline's copy has to be updated too.
- It uses `.thermaline-link`, `list_filter_buttons_top`, `changeform_fullwidth`,
  `UnfoldRelatedFieldWidgetWrapper` (imported directly in one form) and multi-field
  fieldset lines (≈38 admins/inlines).

### How to verify a merge against thermaline (no thermaline env changes needed)

Put the fork's `src/` in front of the installed package with `PYTHONPATH`, using
thermaline's local dev settings only (never production; read thermaline's CLAUDE.md):

```sh
cd ~/thermaline && unset DATABASE_URL DJANGO_SETTINGS_MODULE
source bin/debug.sh && export USE_DEBUG_TOOLBAR=False   # DEBUG=True, local DB
PY=$(poetry env info -p)/bin/python
PYTHONPATH=$HOME/unfold/src $PY manage.py check
PYTHONPATH=$HOME/unfold/src $PY manage.py runserver 127.0.0.1:8765 --noreload
```

What worked well on the 2026-12 sync:
1. `manage.py check` with and without the `PYTHONPATH` override.
2. A script that logs in a superuser with the Django test client and GETs every
   registered admin's changelist, add form and latest-object change form, run once
   against the installed unfold and once against the fork, then diffing status codes.
3. An AST scan of thermaline for every `from unfold... import X` and checking each name
   still exists.
4. Grepping thermaline for options upstream renamed or removed (see the `BREAKING`
   commits in `git log main` since the last sync).
5. Playwright (Firefox) screenshots of the same pages on both servers, plus a scripted
   click-through of the related lookup modal.

Upstream's own tests: `pytest --no-cov` (needs the `dev` dependency group). Run them on
Python 3.12 too, because upstream only tests 3.13+.

## 1. Python API additions

### `changeform_fullwidth` ModelAdmin option

- `src/unfold/admin/base.py`: `changeform_fullwidth = False` flag on `ModelAdmin`
  (mirrors `list_fullwidth`, but for the change **form** rather than the changelist).
- `src/unfold/templates/admin/base.html` (`messages` + `#content` wrappers) and
  `unfold/helpers/header.html` (header inner): drop the `container` class when
  `adminform.model_admin.changeform_fullwidth` is set. The condition is ANDed alongside
  the existing `list_fullwidth` / `is_fullwidth` / `is_popup` checks.
- Upstream deleted the in-repo `docs/` folder (docs now live outside this repo), so this
  option is documented only here.
- **Upstream candidate:** a clean symmetric addition. Keep it minimal/upstreamable.

### `list_filter_buttons_top` ModelAdmin option

- `src/unfold/admin/base.py`: `list_filter_buttons_top = False` flag on `ModelAdmin`.
- Renders the filter Apply/Clear buttons at the **top** of the list filter panel instead
  of the bottom (`unfold/helpers/change_list_filter_vertical.html` includes
  `change_list_filter_actions.html` before or after the filters based on the flag; the
  actions template adjusts borders/padding/margins).
- `change_list_filter_vertical.html` also adds `min-w-0` to the filter container to stop
  vertical filters overflowing the screen.

### `UnfoldRelatedFieldWidgetWrapper` + related-objects lookup ("magnifying glass")

- `src/unfold/widgets.py`: `UnfoldRelatedFieldWidgetWrapper(RelatedFieldWidgetWrapper)`.
  - Adds a search/lookup link that opens the related model's changelist. Overrides
    `get_related_url` / `get_context` to inject `related_url`.
  - Supports `limit_choices_to` (incl. multi-value list filters) by URL-encoding the
    limits onto the changelist URL as query filters. (The kwarg is popped in `__init__`;
    `formfield_for_dbfield` does not pass it, callers that construct the wrapper do.)
  - Upstream separately has `UnfoldAdminRelatedFieldWrapperWidget` (template only). Ours
    is a different class; don't merge the two.
- `src/unfold/admin/mixins/formfield_model_admin.py` (moved from `src/unfold/mixins/` by
  upstream in #2436): `formfield_for_dbfield` swaps in `UnfoldRelatedFieldWidgetWrapper`
  and passes through the related admin's add/change/delete/view permissions (all False
  when the related model has no registered admin).
- `src/unfold/templates/unfold/widgets/related_widget_wrapper.html`: renders the
  `related_url` link (`material-symbols-outlined: search`, `class="related-lookup"`,
  `id="lookup_id_<name>"`) as the first item in the `more_vert` related-links dropdown.
  The dropdown is teleported to `<body>`, so JS must find it by id, not DOM walking.
- **Lookup selection JS lives in `src/unfold/static/unfold/js/app.js`
  (`openPopupInModal`)**, not in `RelatedObjectLookups.js`. Upstream's "related modals"
  (#2284) open every `a.related-lookup` / `a.related-widget-wrapper-link` in an iframe
  modal instead of a popup window, and the iframe's `a[data-popup-opener]` click handler
  writes the value straight into the parent input. Our addition there: when the target
  is a `<select>` (select2 autocomplete), add/select an `<option>` with the clicked
  link's text and dispatch `change` so select2 updates. `RelatedObjectLookups.js` is
  byte-identical to `main` again — don't re-add the old `dismissRelatedLookupPopup`
  change (it's no longer called).
- Known upstream quirk (not ours): after a modal closes, the related-links dropdown
  stays open, because upstream's capture-phase click handler stops the event before
  Alpine's handlers see it.

### Multi-field fieldset lines (restored)

- Upstream removed side-by-side fields (`fieldsets` lines like `("a", "b")`) in #2244
  and deleted the row wrapper/`fieldset_row_classes` tag in #2429. Thermaline relies on
  it heavily, so the fork restores it:
  - `src/unfold/templatetags/unfold.py`: `fieldset_row_classes` tag is back (grid +
    `lg:grid-cols-N` for multi-field lines; hides rows holding a hidden ordering field
    (`hide_ordering_field`) or no visible fields). `fieldset_line_classes` uses
    `lg:border-s lg:first:border-s-0` column dividers and no longer carries
    `form-row` / `last:border-b-0` (the row wrapper does).
  - `src/unfold/templates/unfold/helpers/fieldset_row.html`: row wrapper `<div>` restored.
  - `tests/test_tags.py`: `test_tags_fieldset_row_classes_multiple_fields_in_line`.
- `lg:grid-cols-{1..16}` is safelisted in `styles.css` via `@source inline`, so the
  f-string class compiles.

## 2. Template / layout changes

- **`base_simple.html`**: overridable `{% block content_classes %}` around the `#content`
  container classes.
- **Form error placement**: the errornote/non-field error block was moved OUT of
  `admin/change_form.html` and INTO `admin/base.html` so errors render **above the inline
  tabs** on all admin pages.
- **Capitalized labels** (`|title`): `admin/filter.html` filter title, the five
  `contrib/filters/.../filters_*.html` titles, and `unfold/helpers/form_label.html`.
- **`unfold/helpers/app_list_all.html`**: model links get `pl-4` left padding.
- **Tab UX**: `fieldsets_tabs.html`, `tab_items.html`, `theme_switch.html` get
  `select-none hover:cursor-pointer`. Tab anchors in `tab_items.html` had their
  `href="#..."` fragments **removed** so switching tabs no longer appends a URL fragment.
- **`tab_items.html`**: old warning indicator removed (upstream's error-count badge
  replaces it).
- **`unfold/helpers/edit_inline/inline_links.html`**: inline "Change"/"View" links are
  **always visible** (`inline-block` instead of `group-hover/title:block hidden`), and
  "Change" opens in a new tab (`target="_blank" rel="noopener"`).
- **`unfold/helpers/tab_action.html`**: action dropdown widened `w-52` → `w-72`.
- **Theme before first paint** (`unfold/layouts/skeleton.html` + `styles.css` +
  `app.js`):
  - An inline `<script>` at the top of `<head>` applies `dark`/`light` to `<html>` from
    `localStorage.adminTheme` before CSS loads, so dark mode doesn't flash light.
    It mirrors `app.js`: a theme set in the `UNFOLD` settings locks it (localStorage
    ignored). Upstream dropped Alpine `$persist` (#2430), so the value is now stored raw
    (`dark`); the script also rewrites legacy JSON-encoded values (`"dark"`) to raw.
  - The `unfold-theme-colors` `<style>` block is moved from `<body>` into `<head>`.
  - `styles.css`: `html` gets the base background, and `html[x-cloak]` hides with
    `visibility` (not `display`) so the page loads on the theme background.
  - `app.js` theme binding returns a class **object** (`{dark, light}`) via
    `isDarkTheme()` so Alpine also removes the pre-paint classes. `isDarkTheme()` uses
    `window.parent.matchMedia` like upstream (iframes in related modals).
  - No `<meta name="color-scheme">` (it drew native tooltips with a clipped white
    border); don't reintroduce it.
- Upstream already made `#result_list` wrap (#2186), so the old custom
  `change_list_results.html` change is now identical to `main`.

## 3. CSS (`src/unfold/styles.css`)

A dedicated `/* Custom Styles - Ciaran Sanders */` block at the very end of the file:

- Changelist link styling: `#result_list tbody tr th a` / `td a` → primary color.
- `.thermaline-link` utility class → primary-colored link styling.
- Readonly field distinction: `td[class*="field-"] input[readonly]` gets muted
  `base-100/base-800` bg + default cursor.
- Changeform readonly links: `form .readonly a` → primary color.

Elsewhere in the file: `.tabular-table .select2.select2-container { min-w-80 }`, the
`html` / `html[x-cloak]` rules above, and `x-cloak` uses `@apply !hidden`.

When upstream appends a new section at the end of `styles.css` (e.g. Jedison in this
sync), keep upstream's section and re-append the custom block after it.

### Building the compiled CSS

`src/unfold/static/unfold/css/styles.css` is a build artifact. Upstream switched to the
**standalone Tailwind CLI** (#2250, no `package.json`). Use the same version as the
header of `main`'s compiled file (`/*! tailwindcss v4.3.5 ...`):

```sh
# download once (verify against the release's sha256sums.txt)
curl -L -o /tmp/tailwindcss https://github.com/tailwindlabs/tailwindcss/releases/download/v4.3.5/tailwindcss-linux-x64
chmod +x /tmp/tailwindcss
/tmp/tailwindcss -i src/unfold/styles.css -o src/unfold/static/unfold/css/styles.css --minify
```

Sanity check: building `main`'s `styles.css` with that binary reproduces `main`'s
compiled file byte-for-byte. On conflicts, take either side of the compiled file and
rebuild; never hand-merge it.

## Merge / rebase watch-list (`main` → `custom`)

1. **`requires-python`**: upstream requires `>=3.13` (#2427). The fork keeps
   `requires-python = ">=3.12,<4.0"` in `pyproject.toml` because thermaline is on 3.12
   and Poetry refuses to resolve the dependency otherwise. The code itself still runs on
   3.12 (upstream's suite passes). Drop this override once thermaline moves to 3.13.
   `uv.lock` is left as upstream's (it only matters for developing unfold itself).
   After each sync, re-run the tests on 3.12 and grep for 3.13-only syntax/stdlib.
2. **Upstream file moves**: `admin.py` → `admin/base.py`, `mixins/` → `admin/mixins/`
   (#2436); in-repo `docs/` deleted. Git's rename detection carried our changes across;
   check `git diff main` after the merge to be sure nothing was dropped.
3. **`select2.init.js`** is byte-identical to `main`; don't reintroduce the old reformat.
4. **Warning-icon tab feature** was removed here in favour of upstream's error-count
   badge; don't reintroduce it.
5. **Compiled CSS**: resolve conflicts in `src/unfold/styles.css`, then rebuild (above).
6. **Inline `hide_title` → `show_title`** (#2212, shim removed in #2352): consumers must
   use `show_title = False`. Thermaline's shadowed `stacked_title.html` must read
   `opts.show_title` too.
7. **RTL logical classes**: upstream converted `ml-/mr-/pl-/pr-/left-/right-` to
   `ms-/me-/ps-/pe-/start-/end-`. When a conflict is only that, take upstream's class
   and re-apply our change on top.
8. **htmx 4** (#2426, upstream 0.111.0): the fork ships upstream's htmx 4 unchanged.
   Thermaline loads no htmx of its own, so every `hx-*` template there runs on
   unfold's copy; it was ported to htmx 4 on the 2026-12 sync (`:inherited` targets,
   `htmx:after:request` / `htmx:response:error` / `htmx:error` / `htmx:after:swap`
   event names with `detail.ctx`, `hx-disable`, no `hx-history`, `HX-Target` read as
   `tag#id`, and `htmx.config.noSwap` restoring "don't swap 4xx/5xx" via
   `static/js/admin/htmx_config.js` in `UNFOLD["SCRIPTS"]`). When upstream bumps htmx
   again, grep thermaline for `hx-`, `htmx:` and `HX-` and re-test the dashboard tabs,
   tracking inventory / work center filters and scan forms, the clock page and the
   job schedule New Ship-To dialog.
   Known upstream bug: `app.js`'s `htmx:after:swap` inline re-init handler calls
   `JSON.parse(e.target.dataset.inlineFormset)` without a guard, so any swap of
   content holding `.form-row`s outside an inline formset logs a harmless error.
