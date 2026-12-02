# ContactHub

A browser-based contact management system built with HTML, CSS and vanilla JavaScript for CSE326 coursework.

## Run locally

```bash
git clone https://github.com/riceandcode/CSE326_CA.git
cd CSE326_CA
python -m http.server 8000
```
Open http://localhost:8000.

## Structure

- `index.html`: application interface
- `style.css`, `responsive.css`: layout and responsive styles
- `auth.js`, `storage.js`: client-side account and storage logic
- `contacts.js`, `dashboard.js`, `admin.js`: application modules
- `validation.js`: input validation
- `app.js`: application coordination

## Limitations

This is an educational frontend prototype, not a production identity or contact storage service. Do not enter real credentials or sensitive contact data. Production deployment requires server-side authentication, authorization and persistent storage.

## Manual checks

Test registration, login, contact creation and editing, validation errors, and narrow-screen layouts.
