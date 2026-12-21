# Nuef — women's physiology intelligence

Independent, static research prototype for C-CAMP and collaborator review. [Live demo](https://arya312.github.io/nuef/).

## What the demo includes

- Original Nuef-inspired cream, plum, lilac and lime visual identity and founder introduction.
- Four descriptive metrics (sleep, resting HR, exercise and self-reported energy), with optional reported cycle day as context.
- Fourteen synthetic, editable daily entries, weekly averages and changes, observation coverage, a daily chart and 7/14-day filters.
- Synthetic CSV sample export, current export, validated local import (exact six-column header and 14 dated rows, unique real dates, bounded values and 64 KB maximum); missing values are blank.
- Founding beta, partnership and privacy/contact information.

Data stays in browser memory; reloading restores the sample. This is not AI, clinical validation, diagnosis, treatment, fertility inference or live wearable integration.

## Current gaps vs the original Lovable application

The original project includes backend-based waitlist, partner enquiries, authentication, founder-only data management and a contact/deletion request flow. These are NOT deployed here. This public site does not collect contact or health data and does not pretend to submit forms. A private, permissioned backend is needed before those features can be enabled. Do not copy real signups, credentials or secrets into this public repository.

## Run locally

Open index.html or run python3 -m http.server 8000 and visit http://localhost:8000.

## Deployment

GitHub Pages: Settings → Pages → Deploy from a branch → main → /(root). This is a public research demo, not a service for commercial transactions or sensitive data.

## Next steps

Scientific mentorship, consented usability testing using synthetic observations, secure permissioned data integration, and evaluation of evidence-grounded explanations.

Source code is available for review; no open-source license has been granted.
