# Security Policy

## Reporting a vulnerability

Please **do not** open a public issue for security problems.
Use **GitHub private vulnerability reporting** on the affected repository (Security tab → "Report a vulnerability"),
for example [webmanifest](https://github.com/web-manifest/webmanifest/security/advisories/new).

We aim to acknowledge reports within 3 days and to fix confirmed issues as quickly as possible.

## What counts

- A PNG or manifest that makes the parser or icon generator crash, hang or use excessive memory.
- A way to make the CLI read or write files it shouldn't, for example outside the output folder.
- Generated HTML tags that can be abused for injection from manifest values.

## Important limitation

`check` fetches the URLs you give it and the icon URLs listed in the manifest. Treat fetched content as untrusted, and don't point it at internal addresses from a server that accepts URLs from users.
