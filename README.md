# Convert

A fast, privacy-friendly collection of everyday converters and reference tools.

The site is entirely static: open `index.html` directly for local use, or push to
`main` to deploy it through GitHub Actions.

## Deployment

The workflow deploys the contents of this repository to Hostinger over SSH. Add
these repository secrets before the first deployment:

- `HOSTINGER_HOST` — SSH host name.
- `HOSTINGER_USERNAME` — SSH user.
- `HOSTINGER_SSH_KEY` — private SSH deployment key.
- `HOSTINGER_TARGET_PATH` — document root for `convert.chrisefrost.cloud`.

`HOSTINGER_PORT` is optional and defaults to `22`.

After the first deploy, point the `convert.chrisefrost.cloud` DNS record at the
Hostinger site and add the domain in Hostinger if it is not already attached.

