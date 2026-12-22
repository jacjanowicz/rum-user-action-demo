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

| Step | Element | What happens | Expected, 2nd gen | Expected, 3rd gen |
|---|---|---|---|---|
| 1. Navigate | `index.html` | Full page load | load action | `hard_navigation` |
| 2. Click | `#toggle-details` | DOM change only, no request | no action | `same_view`, `mutation_count > 0`, `requests.count == 0` |
| 3. Click | `#load-data` | XHR + DOM change | XHR action | `same_view` with a request |
| 4. Click | `#nav-about` | `history.pushState` route change | depends on SPA framework support | `soft_navigation` |
| 5. Keystrokes | `#name-input` | Client-side hint, no request | no action | possibly `same_view` (verify) |
| 6. Click | `#nav-page2` | Full page load | load action | `hard_navigation` |

Rows marked "expected" are hypotheses. The point of the demo is to check them.

## Note on the Pages base path

The soft routes use relative URLs (`about`, `./`), so they work under `/<repo>/` on Pages. The route `/<repo>/about` is not a real file, so reloading on that URL returns a 404. The monitor never reloads it, so this does not affect the steps.
