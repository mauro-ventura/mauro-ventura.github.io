# Public GitHub Pages repository

This repository and the deployed site are public. Keep all vehicle operations, application code, workflow state, and credentials in the private automation repository or its secret store.

- Publish only the static index, the OAuth callback, .nojekyll, this file, and the designated Tesla public PEM at .well-known/appspecific/com.tesla.3p.public-key.pem.
- Keep private keys, client secrets, access and refresh tokens, OAuth codes and state, GitHub credentials, cookies, VINs, home coordinates, and real vehicle data out of tracked files, commits, pull requests, logs, and Pages artifacts.
- Keep the callback self-contained. It must clear the URL query promptly, avoid third-party scripts and network requests, and pass the response only to the owner's local onboarding helper.
- Before pushing, inspect the staged paths and content. Confirm any PEM is an EC P-256 public key and check that neither the staged changes nor the history being pushed contains secrets.
