# Hamly ERP: public files

Files that anyone may read, served at <https://irshadstx.github.io/hamly-erp-public/>.

**Everything here is public, including its history.** Never add passwords, API
keys, customer data or source code.

| File | Purpose |
|---|---|
| `app-version.json` | Tells installed apps about new versions |
| `privacy-policy.html` | Privacy policy, opened from the app and the store listings |
| `index.html`, `style.css` | Home page and shared page style |

Do not rename this repository, its owner, `app-version.json` or
`privacy-policy.html`: installed apps use those exact addresses.

## Showing an update alert

Once a new version can be downloaded from a store, edit `app-version.json` for
`android` or `ios` and push:

- `latest`: the new version. Older apps show "Update Available".
- `minimum`: raise it only to force an update. Older apps show "Update
  Required" and cannot be used. It must not be above `latest`.
- `store_url`: the app's store page.

Use the version without the build number, such as `1.1.0`. Changes reach users
within about ten minutes.
