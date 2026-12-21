# Convert

Everyday converters and reference tools, hosted at https://convert.1270101.xyz/.

Open `index.html` in a browser to run the site locally.

Pushes to `main` deploy via GitHub Actions and rsync over SSH, as with Bee.
The workflow uses the `HOSTINGER_SSH_KEY` secret and repository variables
`HOSTINGER_SSH_HOST`, `HOSTINGER_SSH_PORT`, `HOSTINGER_SSH_USER`, and
`HOSTINGER_CONVERT_DEPLOY_PATH`. The destination must be the dedicated Convert
document root: rsync removes files in that folder that are absent from the repo.
