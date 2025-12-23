# rakesh_task_beyondchats

#PHASE 1

Table of Contents

Features

Requirements

Installation

Configuration

Usage

API Endpoints

Console Commands

Database Schema

Features

Scrapes blog articles from BeyondChats' blog page and stores them in a MySQL database.
Provides RESTful API endpoints to retrieve, filter, and update blog articles.
Supports file uploads for adding new article content.
Uses Laravel Sanctum for API authentication.
Includes a console command to run the scraping process.
Filters out duplicate articles by URL.

equirements

PHP >= 8.1

Composer

Laravel >= 10.x

MySQL or another supported database

Node.js and NPM (for frontend assets, if applicable)

Git

Installation

Clone the repository:Bashgit clone https://github.com/rakeshsutar85/rakesh_task_beyondchats.git
cd rakesh_task_beyondchats
cd phase1

Install PHP dependencies

composer install

Set up the database:
Configure your database connection in the .env file:env

DB_CONNECTION=mysql

DB_HOST=127.0.0.1

DB_PORT=3306

DB_DATABASE=beyond_scraper

DB_USERNAME=root
DB_PASSWORD=

Run migrations to create the database schema

php artisan migrate


Run the development server:php

artisan serve

The application will be available at http://localhost:8000.


Run the scraper:

Execute the console command to scrape blog articles:Bashphp artisan app:scrape-beyond-chats

Access API endpoints:

Use tools like Postman or cURL to interact with the API. See the API Endpoints section for details.


API Endpoints

The application provides the following API endpoints under the /api prefix (configured in routes/api.php):


MethodEndpointDescriptionMiddlewareGET/userReturns the authenticated userauth:sanctumGET/run-pythonPlaceholder for running a Python script (not implemented)NoneGET/articlesRetrieves all blog articles, ordered by latestNoneGET/articles/oldest-fiveRetrieves the 5 oldest blog articlesNoneGET/articles/{id}Retrieves a specific blog article by IDNonePOST/articles/{id}/store-newUpdates an article with new content or linkNone
Example Requests

Get all articles:Bashcurl http://localhost:8000/api/articles
Get the 5 oldest articles:Bashcurl http://localhost:8000/api/articles/oldest-five
Update an article with new content:Bashcurl -X POST http://localhost:8000/api/articles/1/store-new \
     -H "Content-Type: application/json" \
     -d '{"new_article": "New content here", "new_article_link": "https://example.com"}'

Console Commands

Scrape BeyondChats Blogs:Bashphp artisan app:scrape-beyond-chatsThis command scrapes blog articles from https://beyondchats.com/blogs/ and saves them to the blog_articles table. It skips duplicate URLs and logs the saved articles to the console.

Database Schema
The application uses a single table, blog_articles, defined in the migration file:

ColumnTypeDescriptionidBig IntegerPrimary keytitleStringArticle titleurlStringUnique URL of the articleexcerptTextArticle excerpt (nullable)contentTextFull article content (nullable)authorStringArticle author (nullable)published_atDatePublication date (nullable)created_atTimestampRecord creation timestampupdated_atTimestampRecord update timestampnew_articleTextNew article content (nullable)new_article_linkTextNew article link (nullable)


#PHASE 2  and PHASE 3

# Article Optimizer – rakesh_task_beyondchats

A full-stack tool to automatically improve and optimize old blog articles for better Google ranking using AI, competitor analysis, and modern SEO practices.

This project consists of:
- **Node.js Backend Script** – Fetches old articles, finds top-ranking competitors, scrapes them, and rewrites the article using OpenAI (GPT-4o-mini).
- **React Frontend Dashboard** – Beautiful, responsive UI to view original vs AI-optimized versions side-by-side.
- **Laravel API Backend** (assumed) – Provides endpoints to fetch and store articles.

## Features

- Automatically processes the 5 oldest articles
- Searches Google (via SerpApi) for top competing articles (excluding your own domain)
- Extracts clean content from competitor pages using `@extractus/article-extractor`
- Rewrites the article in the style, structure, and depth of top-ranking competitors using OpenAI
- Falls back to enhanced original content if AI call fails
- Stores the new optimized version (`new_article`) and top competitor link (`new_article_link`) in the database
- Responsive React dashboard with:
  - Card layout (1–2 columns)
  - Per-article tabs: Original vs Optimized
  - Beautiful Markdown rendering with Tailwind Typography
  - Competitor reference link
  - Refresh button

## Tech Stack

### Backend Script (Node.js)
- Node.js
- axios
- serpapi
- @extractus/article-extractor
- openai (official SDK)
- dotenv

### Frontend Dashboard (React)
- React 18 (Create React App)
- Tailwind CSS v3
- daisyUI (for components & themes)
- @tailwindcss/typography (for beautiful Markdown)
- react-markdown + remark-gfm

### Backend API (Laravel – not included)
- Provides `/api/articles/oldest-five` (GET)
- Provides `/api/articles/{id}/store-new` (POST)

## Project Structure
rakesh_task_beyondchats/
├── phase2/              # Node.js optimization script
│   ├── imdex.js                 # Main script (processes all 5 articles)
│   ├── package.json
│   └── .env
│
├── phase3/             # React frontend
│   ├── public/
│   ├── src/
│   │   ├── App.js                  # Main dashboard component
│   │   └── index.css
│   ├── tailwind.config.js
│   ├── package.json
│   └── .env



## Setup & Installation

### 1. Backend Optimizer (Node.js Script)

```bash
cd backend-optimizer

npm install axios serpapi @extractus/article-extractor openai dotenv

Create .env file:

SERPAPI_KEY=your_serpapi_key_here
OPENAI_API_KEY=sk-your_openai_key_here
YOUR_SITE_DOMAIN=yourdomain.com    # e.g., mysite.com (to exclude from search)

Run the app:

node index.js

2. Frontend Dashboard (React)


# If starting fresh:
npx create-react-app .
# Then install dependencies:
npm install -D tailwindcss@3 postcss autoprefixer daisyui @tailwindcss/typography
npm install react-markdown remark-gfm

npx tailwindcss init -p

Update tailwind.config.js:
JavaScriptmodule.exports = {
  content: ["./src/**/*.{js,jsx,ts,tsx}"],
  theme: { extend: {} },
  plugins: [require("daisyui"), require("@tailwindcss/typography")],
  daisyui: { themes: ["light", "dark", "corporate"] },
};
Replace src/index.css:
CSS@tailwind base;
@tailwind components;
@tailwind utilities;

Start the frontend:
npm start
