# Security and privacy

This is a showcase repository. It contains images, screenshots, documents and text only. It has no application code, no database, no keys and no logins.

## What is safe here

- All names, phone numbers, fees and numbers in screenshots are **sample demo data**. No real member data is shown.
- Images are stripped of hidden metadata (camera, location, software tags).
- Internal database table and function names are not published.
- The production source code is private.

## Rules for this repo

- Never commit `.env` files, keys, tokens or database addresses. The `.gitignore` blocks the common ones.
- Never add screenshots of real members, real receipts or admin pages with real data.
- A secret scan runs on every push (see `.github/workflows/secret-scan.yml`).
- If a secret is ever committed by mistake, deleting it is not enough. Revoke and replace it at the provider first.

## Report a problem

If you find private data in this repo, open a private security advisory under the Security tab, or message the maker through the links in the README.
