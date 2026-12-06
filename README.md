# StayAntipolo — Accommodation Directory Frontend

A responsive frontend prototype based on the uploaded Group 2 project proposal.

## Files
- `index.html` — visitor website, details/login/admin modals
- `styles.css` — green-and-cream visual theme
- `app.js` — search/filter, detail view, admin CRUD, verification flag, localStorage demo data

## Run
Open `index.html` in a modern browser. An internet connection is needed for Bootstrap CDN, Bootstrap Icons, Google Fonts, and the sample photo URLs.

## Demo administrator login
- Email: `admin@antipolo.local`
- Password: `admin123`

## Included functionality
### Visitor
- Browse 15 accommodation entries gathered from Booking.com result sections (resorts, inns/hotels, homestays/condos)
- Search by name/keyword
- Filter by type, area, and displayed nightly amount (some entries use PHP and others USD)
- View sample photos, description, starting nightly price, location, contact number when available, and last-updated date
- Contact owner through the device's `tel:` handler
- See “Needs Verification” when a listing is older than the demo threshold

### Administrator
- Demo login
- Dashboard counts
- Add, edit, and remove listings
- Search listings in the admin table
- Listing updates are saved in browser localStorage

## Important project notes
- This is a **frontend-only prototype**. It has no database, server-side authentication, or multi-user synchronization.
- The PDF says the verification period is “a set period” but does not specify its length. This prototype uses **90 days as an adjustable demo default** in `app.js` (`VERIFY_DAYS`).
- The 15 accommodation names and indicative starting prices were copied from Booking.com result sections discussed in the chat. They are not guaranteed quotes for the specified dates and may be date-, room-, tax-, and currency-dependent. Some results showed USD and others PHP; no currency conversion was applied. All entries are marked “Needs Verification”. Exact barangay/address, direct contact number, owner-confirmed price range, and property-specific photos were not consistently available and must be verified before public presentation. The displayed photos are generic illustrative images, not confirmed photos of the named properties. “Last updated” is the date the sample data was added to this prototype, not confirmation by the property owner.
- The admin credentials are hard-coded for demonstration only. Do not use this approach for a deployed system.
- No booking, payment, ratings/reviews, or GPS navigation are implemented, consistent with the proposal's scope.

## Booking.com sample data
- Search context supplied: Antipolo, 17–18 December 2026, 2 adults, 1 room.
- Displayed prices are labelled “From” and shown in the currency supplied by the earlier Booking.com result summary.
- The budget filter compares numeric amounts; because currencies differ, do not use it to compare a PHP amount directly with a USD amount.
- Every imported listing starts as unverified. An admin should confirm details with the property before treating it as current.

## Antripolo redesign
The supplied gege.pdf provides the visual reference, sample PHP prices, addresses and embedded photos. The 12 reference listings are combined with seven remaining earlier listings (19 total). Reference rates replace overlapping earlier rates; all imported entries need verification. Photos extracted from the mockup are not independently verified; Bosay and other unmatched photos are placeholders. Favorites and admin changes are local to the browser. The detail gallery, map, Facebook and amenities show unavailable states where data is missing. No ratings are implemented because the original project excludes reviews/ratings. PHP budget filters exclude USD and unknown prices. Demo login is not secure production authentication. A new storage key avoids stale sample data; old browser edits are not migrated. Upload assets/ along with the HTML, CSS and JS files.
