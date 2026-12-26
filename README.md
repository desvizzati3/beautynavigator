# Beauty Navigator

A web app that helps users find makeup products that match their **skin tone** and **undertone**.

Group project for the Web Programming 2 course. I worked on the **frontend**.

## Features

- **Find My Makeup:** pick your skin tone and undertone (warm, cool, or neutral) to get matching product recommendations
- **Product catalog**, browsable by category
- **Product details** with user reviews
- **Accounts:** register, log in, and manage your profile
- **Admin:** add, edit, and delete products

## Tech stack

- Laravel 11 (PHP 8.2) with Laravel Breeze for authentication
- Blade, Tailwind CSS, Flowbite, and Alpine.js
- SQLite by default (MySQL also works)
- Vite

## Run it locally

Requirements: PHP 8.2+, Composer, and Node.js.

```bash
git clone https://github.com/desvizzati3/beautynavigator.git
cd beautynavigator

composer install
npm install

cp .env.example .env
php artisan key:generate
php artisan migrate --seed

npm run build
php artisan serve
```

Open http://127.0.0.1:8000.
