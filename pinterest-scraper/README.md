# Pinterest Scraper

A React-based web application for scraping Pinterest images using the Pinterest API through Apify.

## Prerequisites

- Node.js (v16 or higher)
- npm or yarn package manager
- Apify account

## Setup Instructions

1. Clone the repository:
```bash
git clone <your-repository-url>
cd pinterest-scraper
```

2. Install dependencies:
```bash
npm install
```

3. Get Apify API Token:
   - Visit [Apify Console](https://console.apify.com/)
   - Sign up for a new account or log in if you already have one
   - Go to "Integrations" in your account settings (https://console.apify.com/account/integrations)
   - Click on "API Token" section
   - Click "Generate new token" button
   - Give your token a name (e.g., "Pinterest Scraper")
   - Copy the generated API token

4. Set up environment variables:
   - Copy `.env.example` to create a new `.env` file:
     ```bash
     cp .env.example .env
     ```
   - Open `.env` and replace `your_apify_api_token_here` with your actual Apify API token:
     ```
     VITE_APIFY_API_TOKEN=your_apify_api_token_here
     ```

5. Start the development server:
```bash
npm run dev
```

The application will be available at `http://localhost:5173`

## Using the Apify Integration

This scraper uses Apify's [Pinterest Search Scraper](https://apify.com/easyapi/pinterest-search-scraper) actor. With your API token:

- You get access to Apify's Pinterest scraping capabilities
- The scraper handles Pinterest's rate limiting and blocking
- Results are cached in Apify's storage
- You can scrape up to 1000 results per month on the free plan

## Available Scripts

- `npm run dev` - Start the development server
- `npm run build` - Build the project for production
- `npm run preview` - Preview the production build
- `npm run lint` - Run ESLint for code linting

## Environment Variables

| Variable | Description |
|----------|-------------|
| VITE_APIFY_API_TOKEN | Your Apify API token from the Apify Console |

## Important Notes

- Never commit your `.env` file to version control
- The API token should be kept secure and not shared publicly
- Free Apify accounts have usage limits (check your plan details)
- Consider rate limiting in your application to avoid exceeding quotas

## Tech Stack

- React 19
- Vite 7
- ESLint for code quality
- Apify API for Pinterest data scraping

## License

This project is private and not intended for distribution.
