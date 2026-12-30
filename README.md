# Zuurberg Mountain Village website

A responsive four-page static website based on the supplied Emergent homepage design and extended to the rooms, experiences and contact pages.

## Pages
- `index.html` — lodge overview and homepage
- `rooms.html` — Manor family suites, Edwardian Village Cottages and rates guidance
- `activities.html` — Addo safari experiences, lodge facilities, Zuurberg trails and heritage
- `contact.html` — contact details, map, directions and enquiry email

## Booking
All booking calls to action use the existing NightsBridge reservation link:
https://www.nightsbridge.co.za/bridge/book?bbid=16727

## Deployment
The repository includes a GitHub Actions workflow at `.github/workflows/pages.yml` to publish the root directory to GitHub Pages whenever changes are pushed to `main`.

The enquiry form currently prepares an email using the visitor's email application; it does not store submissions in a website database. Images are externally hosted. Accommodation rates and activity prices are indicative and should be confirmed directly with the lodge before booking.
