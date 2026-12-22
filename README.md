# RUM user action demo

Static page for comparing what 2nd gen (RUM Classic) and 3rd gen (new RUM) capture as user actions in a browser monitor step.

## Deploy (GitHub Pages, straight from git)

1. Push this folder as the root of a repository.
2. Settings > Pages > Source: "Deploy from a branch", branch `main`, folder `/ (root)`.
3. The site is served at `https://<user>.github.io/<repo>/`.

## Instrument

Paste the RUM JavaScript snippet of your Dynatrace frontend into the `<head>` of `index.html` and `page2.html`, where the placeholder comment is.

**This repository and the site are public.** Every branch of a public repository is public, and the snippet is visible in the served page source anyway. It is not a credential, but it exposes the identifier and beacon URL of your Dynatrace environment. Commit it only if you accept that, ideally with a non-production environment.

## Cases and steps for the monitor

Billing: per the Dynatrace clickpath billing page, a step is billable only if it triggers a web request, in any generation. Billing therefore cannot show the difference. Compare the actions themselves.

3rd gen rules (user actions page): `click`, `change`, `drop` and `Enter` create an action; `same_view` needs an XHR or fetch after the interaction; scroll and other keys do not create actions. RUM Classic triggers: click, keypress, scroll, touch.

| Step | Element | What happens | Expected, 2nd gen | Expected, 3rd gen |
|---|---|---|---|---|
| 1. Navigate | `index.html` | Full page load | load action | `hard_navigation` |
| 2. Click | `#toggle-details` | DOM change only, no request | no action, not billable | no action, not billable |
| 3. Click | `#load-data` | XHR + DOM change | action, billable | `same_view` with a request, billable |
| 4. Click | `#nav-about` | `history.pushState` route change | depends on SPA framework support | `soft_navigation` if the view change is detected (verify) |
| 5. Keystrokes | `#name-input` | Client-side hint, no request | no action | no action |
| 6. Click | `#nav-page2` | Full page load | load action | `hard_navigation` |
| 7. Keystrokes `abc`, no Enter | `#search-input` | fetch on every keystroke | action (keypress trigger) | no action (`key_press` counts only with Enter) |
| 8. Scroll down | page | fetch after scrolling 200 px | action (scroll trigger) | no action (scroll is no trigger) |
| 9. Select option | `#color-select` | `change` event, then fetch | unknown | `same_view` (`change` trigger) |
| 10. Click | `#delayed-load` | fetch 400 ms after the click | maybe no action (async JS only partly supported) | `same_view` |

Rows 7 and 8 are the strongest candidates for "action in 2nd gen, none in 3rd gen". Rows 9 and 10 are the candidates for the opposite. Rows marked "expected" are hypotheses taken from the documentation. The point of the demo is to check them.

## Note on the Pages base path

The soft routes use relative URLs (`about`, `./`), so they work under `/<repo>/` on Pages. The route `/<repo>/about` is not a real file, so reloading on that URL returns a 404. The monitor never reloads it, so this does not affect the steps.
