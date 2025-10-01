# Pinterest Scraper

A React-based web application for scraping Pinterest images using the Pinterest API.

## Prerequisites

- Node.js (v16 or higher)
- npm or yarn package manager
- Pinterest Developer Account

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

3. Get Pinterest API Key:
   - Visit [Pinterest Developer Portal](https://developers.pinterest.com/)
   - Log in or create a new account
   - Navigate to "Apps" and create a new application
   - Once created, you'll receive an API key
   - Copy the API key for the next step

4. Create a `.env` file in the root directory:
```bash
VITE_PINTEREST_API_KEY=your_api_key_here
```

5. Start the development server:
```bash
npm run dev
```

The application will be available at `http://localhost:5173`

## Available Scripts

- `npm run dev` - Start the development server
- `npm run build` - Build the project for production
- `npm run preview` - Preview the production build
- `npm run lint` - Run ESLint for code linting

## Environment Variables

| Variable | Description |
|----------|-------------|
| VITE_PINTEREST_API_KEY | Your Pinterest API key from the Developer Portal |

## Important Notes

- Make sure to never commit your `.env` file to version control
- The API key should be kept secure and not shared publicly
- Rate limits may apply based on your Pinterest API plan

## Tech Stack

- React 19
- Vite 7
- ESLint for code quality
- Pinterest API for data fetching

## License

This project is private and not intended for distribution.
