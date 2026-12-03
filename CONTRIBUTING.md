---
layout: page
title: Contributing
---

Anyone may submit a privacy policy, terms of service, or similar agreement for an app.

## Add or update an app

1. Fork [https://github.com/7x24-org/7x24.org](https://github.com/7x24-org/7x24.org) and create a branch.
2. Add one folder at the repository root. Name it with lowercase letters, numbers, and hyphens, for example `my-app`.
3. Put the agreement files directly in that folder:
   - `privacy-policy.md` for the privacy policy
   - `terms-of-service.md` for the terms of service
   - another English file name in the same folder when needed, such as `eula.md` or `cookie-policy.md`
4. Start each file with this header so GitHub Pages renders it:

   ```yaml
   ---
   layout: page
   title: Privacy Policy
   ---
   ```

5. Open a pull request.

`_template/privacy-policy.md` and `_template/terms-of-service.md` are starters you can copy. That folder is not published. Replace the template text with the app's own agreement.

A file is published without the `.md` suffix. `my-app/privacy-policy.md` becomes [https://www.7x24.org/my-app/privacy-policy/](https://www.7x24.org/my-app/privacy-policy/).

## Submission rules

Sending a pull request means you have the right to publish the text and you allow it to be hosted at www.7x24.org. Write the documents in English. Agreement text stays the submitter's document. This repository does not grant a software license over those documents.
