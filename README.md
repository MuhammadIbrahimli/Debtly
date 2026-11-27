# Debtly

Debtly is a small, offline-first web app for keeping a shared record of expenses with friends or colleagues. It is designed for everyday shared costs such as meals, rides, and group outings.

## Features

- Record and review group expenses in the browser
- Keep data locally in the browser without accounts or a hosted application backend
- Share and merge a group ledger using encrypted, compressed URL or QR payloads
- Use the app offline after it has been loaded as a Progressive Web App
- Merge concurrent entries by their identifiers and timestamps

The project is a single-page application in `index.html`, using Alpine.js and Tailwind CSS from CDNs. Its synchronization feature sends encrypted data in a URL or QR code, so treat shared links and group passcodes as sensitive.

## Run locally

No build step is required. Open `index.html` in a browser, or serve the repository with a local static server:

```bash
python -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000).

## Privacy

The app does not require a central database or user account. Expense data is stored in browser storage. When you use sharing or synchronization, the encrypted payload is carried in the link or QR code that you choose to share.

## License

MIT. See [LICENSE](LICENSE).