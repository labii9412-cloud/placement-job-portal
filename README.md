# Job & Application Tracker Portal

A full-stack web application built to help users manage job opportunities and track their application progress.

## Tech Stack

- Laravel
- PHP
- Vue.js 3
- Inertia.js
- Tailwind CSS
- MySQL
- Vite
- Node.js
- Composer

## Requirements

- PHP 8.3+
- Composer
- Node.js 18+
- NPM
- MySQL

## Installation

1. Clone the repository:

```bash
git clone https://github.com/labii9412-cloud/placement-job-portal.git
cd placement-job-portal
```

2. Install PHP dependencies:

```bash
composer install
```

3. Install frontend dependencies:

```bash
npm install
```

4. Configure environment:

```bash
copy .env.example .env
php artisan key:generate
```

5. Configure your MySQL database credentials in `.env`.

6. Run database migrations:

```bash
php artisan migrate
```

7. Build frontend assets:

```bash
npm run build
```

8. Start the development server:

```bash
php artisan serve
```

For frontend development:

```bash
npm run dev
```

## Security

- Never commit `.env` files.
- Never share real passwords or credentials.
- Use sample or fake data during development.

## Project Status

Week 1: Project Bootstrap and Environment Setup.

## License

This project is for educational and internship purposes.