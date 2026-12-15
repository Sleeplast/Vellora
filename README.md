# Vellora

A full-stack media catalog and watchlist web application built with **Laravel** and **Tailwind CSS**. Vellora allows users to discover movies and shows, manage personal watchlists, curate custom playlists, and share reviews and ratings, alongside an admin panel for catalog management.

## Features

- **Media Discovery & Search**: Browse media catalogs by type (`/browse/{type}`), view detailed media pages (`/tayangan/{id}`), and search across titles.
- **User Authentication & Profile**: Register, log in, log out, and view an interactive user profile (`/profile`).
- **Personal Watchlist**: Add media to a watchlist, track watch status, update entries, and remove items.
- **Custom Playlists**: Create, edit, and delete playlists, and organize media items inside them.
- **Reviews & Ratings**: Post and delete user reviews on media pages.
- **Admin Panel**: Manage media entries, genres, actors, and characters through full CRUD operations (`/admin/panel`).

## Tech Stack

- **Backend**: PHP 8.3+, Laravel 13
- **Frontend**: Blade Templates, Tailwind CSS 4, Vite 8
- **Database**: SQLite (default via `.env.example`, configurable for MySQL/PostgreSQL)
- **Testing**: PHPUnit 12

## Prerequisites

Make sure you have the following installed on your machine:

- PHP >= 8.3 (with required Laravel extensions)
- Composer
- Node.js & npm

## Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/Sleeplast/Vellora.git
   cd Vellora
   ```

2. **Quick Setup (Recommended)**

   This repository includes a Composer setup script that installs PHP & Node dependencies, creates `.env`, generates the app key, runs migrations, and builds frontend assets:

   ```bash
   composer run setup
   ```

3. **Manual Setup (Alternative)**

   ```bash
   composer install
   cp .env.example .env
   php artisan key:generate
   touch database/database.sqlite
   php artisan migrate
   npm install
   npm run build
   ```

4. **Seed Sample Media Data (Optional)**

   ```bash
   php artisan db:seed --class=MediaSeeder
   ```

## Running Locally

Start the Laravel development server, queue listener, log tailer, and Vite dev server concurrently:

```bash
composer run dev
```

Or run them individually in separate terminals:

```bash
php artisan serve
npm run dev
```

Then open `http://127.0.0.1:8000` in your browser.

## Running Tests

```bash
composer run test
```

## Project Structure

```text
├── app/
│   ├── Http/Controllers/   # Auth, Home, Media, Watchlist, Playlist, Review, Profile, Admin
│   └── Models/             # Media, Genre, Actor, Character, Watchlist, Playlist, Review, User
├── database/
│   ├── migrations/         # Relational schema for media, genres, cast, watchlists, playlists, reviews
│   └── seeders/            # DatabaseSeeder & MediaSeeder
├── resources/views/        # Blade templates (auth, media, playlists, profile, watchlist, admin)
└── routes/web.php          # Web routes
```

## License

This project is open-sourced software licensed under the [MIT license](https://opensource.org/licenses/MIT).
