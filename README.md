# charaf-transport

A website built for a client in the commercial vehicle / transport sector. It presents vehicles (trucks) for sale with an AJAX advanced search, plus services, blog, team, about and contact pages, and is managed through a Voyager admin panel.

## Built on

- [Laravel 8](https://laravel.com) application skeleton (MIT, © Taylor Otwell)
- [Voyager](https://voyager.devdojo.com) admin package (`tcg/voyager`, MIT) for the `/admin` back office and content BREAD
- The "Cmart" HTML car-dealer template for the front-end markup, CSS skins and JS (third-party; see `public/css/style.css`)
- Bootstrap, jQuery, Leaflet, Slick, Font Awesome and other bundled front-end libraries in `public/`

The custom work is the Blade views, controllers, models, routes and localisation on top of these.

## What it contains

- **Home page** (`resources/views/home/`): banner, featured trucks, latest offers, advantages, team and blog teasers, and an advanced search box
- **Vehicle search** (`VehiclesController`): filters by manufacturer, model, location, year, condition, transmission and price range, paginated and returned as a rendered partial for AJAX loading; vehicle detail pages
- **Services and blogs** (`ServicesController`, `BlogsController`): paginated listings with AJAX paging and detail pages
- **Team page**, **about page**, **contact form** (stored in a `contacts` table) and **newsletter sign-up**
- **Localisation**: a session-based locale switcher (`/locale/{locale}`) and `Localization` middleware, with language files for English, Arabic and German
- **Admin**: Voyager routes under `/admin`; Voyager seeders are in `database/seeders/`

## Stack

PHP 7.3+/8, Laravel 8, Voyager 1.5, MySQL, Blade, jQuery, Laravel Mix. Laravel Sail Docker files are included in `docker/`.

## Running locally

```bash
composer install
cp .env.example .env
php artisan key:generate
# set DB_* values in .env, then:
php artisan migrate
php artisan db:seed --class=VoyagerDatabaseSeeder
npm install && npm run dev
php artisan serve
```

Note: the migrations only cover Laravel's default tables. The content tables (`vehicles`, `services`, `blogs`, `teams`, etc.) were created through Voyager and are not included in the repository, so a database export is needed to run the site with data.

## Structure

```
app/                  Eloquent models and HTTP controllers
resources/views/      Blade templates (home, vehicles, services, blogs, team, contact)
resources/lang/       en / ar / de translations
routes/web.php        Site routes and Voyager admin routes
public/               Template CSS/JS, fonts and images
```
