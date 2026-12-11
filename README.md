# Events Leads Scanner

A lightweight, mobile-friendly lead capture tool for collecting business-card details at events. Photograph a business card, have the connected Google Apps Script service extract its details, review and edit the result, then save the lead with event, follow-up, and consent information.

The project is a single static HTML page. It has no build step, framework, or package dependencies.

## Features

- Capture a card with a device camera or choose an image from the device.
- Add up to three card photos, such as the front and back.
- Resize and compress photos in the browser before sending them for extraction.
- Review and edit the extracted name, company, designation, phone, email, and address.
- Add a lead warmth rating (`hot`, `warm`, or `cold`), notes, and contact consent.
- Record the event associated with each lead.
- Show the number of leads saved on the current day.
- Enter lead details manually when a card image is unavailable.
- Use a responsive interface designed for mobile screens.

## How it works

1. Enter an event name. The name is saved in browser `localStorage` for the current day.
2. Take or select a business-card photo. The page scales the image to a maximum dimension of 1600 pixels and encodes it as JPEG.
3. Select **Read card** to send the image data to the configured Google Apps Script web app for extraction.
4. Review and correct the returned details, then add warmth, notes, and consent.
5. Select **Save lead** to send the completed lead to the same web app.

The browser stores only the current day's event name and saved-lead count. Lead records are sent to the configured backend; they are not stored as a local lead database by this page.

## Requirements

- A modern browser with JavaScript, `localStorage`, and image support.
- A camera-enabled device for taking photos (optional; existing images can be selected instead).
- A deployed Google Apps Script web app that implements the extraction and save actions described below.
- Internet access when reading or saving leads.

## Run locally

No dependencies or build tools are required. Open `index.html` in a browser to inspect the interface. To try the full workflow, configure and deploy the backend first, then serve the page from a web server. HTTPS hosting is recommended, especially for camera access on mobile devices.

For example, after installing Python, run this from the project directory:

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000>. The local server is only for serving the static page; it does not provide the extraction or lead storage service.

## Backend configuration

The page sends JSON `POST` requests to the Google Apps Script web app URL and includes a PIN with each request. The URL and PIN are currently defined near the top of the `<script>` section in `index.html`:

```js
const url = '...';
const pin = '...';
```

Set these values to match your own Apps Script deployment and its configured PIN. Deploy the script as a web app with access settings appropriate for your use, and verify that it returns JSON responses. Do not treat a PIN embedded in a public web page as a secret or strong authentication: anyone who can load the page can inspect its JavaScript and requests. Restrict access and protect the backend and its stored data accordingly.

### Request contract

The page sends the following actions:

- **Extract:** `{ "action": "extract", "images": ["...base64...", "..."], "pin": "..." }`
  - `images` contains up to three JPEG image payloads as base64 strings without the data-URL prefix.
  - Return a JSON object with any recognized fields: `name`, `company`, `designation`, `phone`, `email`, `address`, and `notes`.
- **Save:** `{ "action": "save", "event": "...", "warmth": "...", "consent": true, "name": "...", "company": "...", "designation": "...", "phone": "...", "email": "...", "address": "...", "notes": "...", "pin": "..." }`
  - `warmth` is `hot`, `warm`, `cold`, or an empty string.
  - Return valid JSON without an `error` field when the save succeeds. A response containing an `error` field is shown to the user as a failure.

The page sends the request body as JSON with the `text/plain;charset=utf-8` content type. The Apps Script deployment must accept that request format and return a response the browser can read.

## Deploy the page

Because this is a static site, publish `index.html` and `README.md` using any static hosting provider. For GitHub Pages, enable Pages for the repository's `main` branch and repository root. Configure the Apps Script URL and PIN in `index.html` before publishing, and review the security note above before collecting real contact information.

## Privacy and data handling

- Card images are sent to the configured Apps Script service only when **Read card** is selected.
- Lead fields are sent to that service only when **Save lead** is selected.
- The event name and daily saved count are kept in the current browser's `localStorage`; clearing browser data removes them.
- Do not collect or transmit contact details without appropriate permission. The consent checkbox records the user's selection as part of the save request; the backend determines how it is stored.
- Use HTTPS and secure the Apps Script endpoint and its destination storage. The client-side PIN is visible to page visitors.

## Troubleshooting

- **“No connection to the script”**: Check the device's internet connection and the configured web app URL.
- **“Script not reachable”**: Check that the Apps Script deployment is active and returns JSON; redeploy with access settings that allow the page to call it.
- **PIN rejected**: Make sure the PIN in `index.html` matches the backend's configured `APP_PIN`.
- **Scan failed**: Try a clearer, well-lit photo with the card filling most of the frame. You can remove a photo, add another side, or enter details manually.
- **Camera unavailable**: Open the page in a supported mobile browser over HTTPS, or choose an existing image instead.

## Project files

- `index.html` — the complete user interface and client-side workflow.
- `README.md` — setup, backend contract, deployment, and usage notes.
