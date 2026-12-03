---
layout: page
title: 7x24.org
---

7x24.org hosts privacy policies, terms of service, and other agreements for apps. The site is public. Anyone may add or update a document by opening a pull request.

The source repository is [https://github.com/7x24-org/7x24.org](https://github.com/7x24-org/7x24.org).

## Repository

- Site: [https://www.7x24.org](https://www.7x24.org)
- Repository: [https://github.com/7x24-org/7x24.org](https://github.com/7x24-org/7x24.org)

## How addresses work

Each app has one folder at the root of the repository. Put agreement files directly in that folder. Open an agreement with its full address.

Name the folder with lowercase letters, numbers, and hyphens, for example `my-app`.

- `my-app/privacy-policy.md` is published at [https://www.7x24.org/my-app/privacy-policy/](https://www.7x24.org/my-app/privacy-policy/)
- `my-app/terms-of-service.md` is published at [https://www.7x24.org/my-app/terms-of-service/](https://www.7x24.org/my-app/terms-of-service/)

Add another agreement in the same folder when the app needs it, such as `eula.md` or `cookie-policy.md`. Public addresses leave off `.md`.

## Add an app

1. Fork [https://github.com/7x24-org/7x24.org](https://github.com/7x24-org/7x24.org).
2. Create a folder named after the app.
3. Add the agreement files in that folder. Copy `_template/privacy-policy.md` and `_template/terms-of-service.md` when you want a starting point. The `_template` folder is not published.
4. Open a pull request.

Each file needs this header so GitHub Pages renders it:

```yaml
---
layout: page
title: Privacy Policy
---
```

More detail is in [CONTRIBUTING.md](https://github.com/7x24-org/7x24.org/blob/main/CONTRIBUTING.md).

## Submission rules

Anyone may submit. Sending a pull request means you have the right to publish the text and you allow it to be hosted at www.7x24.org. Write the documents in English. Agreement text stays the submitter's document. This repository does not grant a software license over those documents.
