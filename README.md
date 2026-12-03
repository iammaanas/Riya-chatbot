# WanderWise — Your AI Travel Companion

A responsive travel-planning website concept with a curated, rule-based chatbot.

## Run locally
No build tools or dependencies are required. Clone the repository and open `index.html` in a browser:

```bash
git clone https://github.com/iammaanas/Riya-chatbot.git
cd Riya-chatbot
```

You can also use VS Code Live Server for a local preview.

## Features
- Responsive landing page with destination search and India/international filters
- Eight destination cards with indicative budgets
- Six sample travel packages with category filters, inclusions, exclusions and detail modals
- Hotel search, category filters and sample property cards with external booking-provider links
- Expandable travel guidance and interactive pre-trip checklist
- Floating WanderWise AI chat assistant with curated answers for destination ideas, budget, season, travel style, packages, hotels and travel guidelines
- FAQ, newsletter demo, mobile navigation and contact/about sections

## Important demo limitations
- The chatbot uses predefined, rule-based responses; no AI model/API is connected.
- Destination, package and hotel prices are illustrative estimates, not quotes.
- Hotel links open a third-party provider; this project does not check availability or make reservations.
- No live weather, visa, currency, flight or booking data is fetched. Always verify entry rules with official government sources.
- Newsletter submission is a front-end demo and does not collect or store email addresses.

## Customisation
The destination, package and hotel sample data are defined near the top of the inline JavaScript in `index.html`. Chatbot intent matching is handled by the `reply()` function. The response function can later be replaced with an AI API integration while keeping the chat interface.

## Tech
HTML, CSS and vanilla JavaScript. Google Fonts and Unsplash-hosted images are loaded from the web.
