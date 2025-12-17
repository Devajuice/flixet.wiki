# Getting Started

This guide will help you set up Flixet locally on your machine.

## Prerequisites

Before you begin, ensure you have:
- Node.js (v18 or higher)
- npm or yarn package manager
- TMDB API key ([Get one here](https://www.themoviedb.org/settings/api))
- Git installed

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/devajuice/flixet.git
cd flixet
```

### 2. Install Dependencies

```bash
npm install
# or
yarn install
```

### 3. Environment Setup

Create a `.env.local` file in the root directory:
```bash
NEXT_PUBLIC_TMDB_API_KEY=your_api_key_here
NEXT_PUBLIC_SITE_URL=http://localhost:3000/
```

### 4. Run Development Server

```bash
npm run dev
# or
yarn dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Project Structure
```bash
flickster/
├── app/
│ ├── page.js # Home page
│ ├── movies/
│ │ └── [id]/ # Movie details
│ ├── tv/
│ │ └── [id]/ # TV show details
│ └── search/ # Search page
├── components/
│ ├── Header.js
│ ├── Footer.js
│ ├── MovieCard.js
│ └── VideoPlayer.js
├── public/
│ └── favicon.ico
├── styles/
│ └── globals.css
└── next.config.js
```

## Next Steps

- [Configure API Settings](API-Configuration)
- [Explore Features](Features)
- [Deploy to Vercel](Deployment-Guide)
