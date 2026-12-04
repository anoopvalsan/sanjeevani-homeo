# Sanjeevani Homeo

Live website: https://homeo.zedqhub.com

Six responsive pages: Home, About, Our care, Your visit, Appointments, Privacy. Roboto typography, dark forest palette, full-width photographic hero, colorful SVG icons, sticky navigation, pill hover effects, motion with reduced-motion support and clean directory URLs.

## Build

Requires Python 3 and Node.js 20+; no package dependencies.

```sh
python3 build.py
node --check worker/index.js
```

`build.py` generates static HTML under `site/` and the server worker at `dist/server/index.js`. Deploy the worker with a private R2 binding named `BUCKET`. The production website is hosted through Sites/Cloudflare; GitHub stores its source. GitHub Pages alone cannot run the appointment backend.

## Appointments

POST `/api/appointments` validates fields, origin and consent, then stores a JSON request in private R2 at `appointments/<reference>.json`. There is no public read endpoint. Clinic administrators need authorised storage access to review requests. No email/SMS notifications or calendar availability integration are configured. Preferred dates are requests, not confirmed appointments.

Do not publish real patient data, credentials or R2 contents in this repository. No clinic phone, address, doctor credentials, testimonials or opening hours were supplied.

## Checks

Worker syntax, all page routes and 404 behavior, internal links, prohibited-symbol scan and appointment persistence with a mocked private bucket were checked. Production HTTPS was verified.
