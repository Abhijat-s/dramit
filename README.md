# Dr. Amit Kumar Sinha — Official Website

Website for **Dr. Amit Kumar Sinha**, Bihar's First National Board Certified Joint Replacement Surgeon.

## Tech Stack
- Pure HTML5 / CSS3 / Vanilla JavaScript (frontend)
- Express.js (Node server for Railway hosting)

## Local Development

```bash
npm install
npm start
# → http://localhost:3000
```

## Deploy to Railway

1. Push this repo to GitHub
2. Go to [railway.app](https://railway.app) → New Project → Deploy from GitHub repo
3. Select this repository
4. Railway auto-detects Node.js and runs `npm start`
5. Your site will be live at a `.railway.app` URL

## File Structure

```
├── public/
│   ├── index.html      # Main website page
│   ├── style.css       # All styles
│   └── script.js       # Interactivity (nav, FAQ, form)
├── server.js           # Express server
├── package.json
└── README.md
```

## Customisation

- **Contact details**: Edit `public/index.html` — search for phone numbers and WhatsApp links
- **Doctor photo**: Replace the `<img src="...">` in the hero section with a local image in `public/`
- **Colours**: Edit CSS variables at the top of `public/style.css`
