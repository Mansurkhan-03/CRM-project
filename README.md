# CRM · Client and company management

A full-stack workspace for keeping client records linked to their companies. Staff can search records, edit contact details and manage user accounts from separate Vue views.

| Layer | Technologies | Entry points |
| --- | --- | --- |
| Web app | Vue 3, Pinia, Axios, Tailwind CSS | [Clients](crm-vue/src/views/ClientsView.vue) · [Companies](crm-vue/src/views/CompaniesView.vue) · [Users](crm-vue/src/views/UsersView.vue) |
| API | PHP, Symfony 7.4, API Platform, JWT | [Controllers](crm-api/src/Controller) · [Authentication](crm-api/config/packages/security.yaml) |
| Data | Doctrine ORM, MySQL | [Entities](crm-api/src/Entity) · [Migrations](crm-api/migrations) |

## Follow a client record

Start in the [client list](crm-vue/src/views/ClientsView.vue), which shows the company associated with each client. The [Pinia stores](crm-vue/src/stores/clients) handle loading and editing. On the server, [Client](crm-api/src/Entity/Client.php) describes the relationship to [Company](crm-api/src/Entity/Company.php).

## Run locally

Use PHP 8.2 or later with the extensions required by Composer (including PDO MySQL), Composer 2, MySQL, Node.js 22.12+ and npm. Start with a fresh database dedicated to this project.

### 1. Configure the API

In `crm-api/.env.local`, set the following values for your own development machine.

| Variable | Local configuration |
| --- | --- |
| `DATABASE_URL` | A MySQL connection URL for your empty `crm_local` database, including the database server version |
| `APP_SECRET` and `JWT_PASSPHRASE` | Separate private values generated for this checkout |
| `JWT_SECRET_KEY` and `JWT_PUBLIC_KEY` | Paths to the local JWT private and public keys under `config/jwt/` |
| `CORS_ALLOW_ORIGIN` | An origin pattern matching your Vite server, e.g. `^http://localhost:5173$` |

Keep local credentials and keys out of Git. From the repository root, run the following on first setup. If you already have a key pair, skip the key generation step.

```sh
cd crm-api
composer install
php bin/console lexik:jwt:generate-keypair
php bin/console doctrine:migrations:migrate
php -S localhost:9999 -t public public/index.php
```

Leave the development server running. The bundled frontend uses `http://localhost:9999/api` in both the [Axios client](crm-vue/src/api/axios.js) and [login store](crm-vue/src/stores/user/authorization.js).

### 2. Start the frontend

In another terminal, start from the repository root.

```sh
cd crm-vue
npm ci
npm run dev
```

Open the address printed by Vite. If the port changes, update the allowed origin. Run `npm run build` from `crm-vue/` to check the production build.

### 3. Check the workflow

For a fresh local database, create a test account using `POST /api/users` with a JSON body containing `name`, `email` and `password`. Use the same email and password to sign in through the UI.

Create a company, add a client linked to it and reload the client list. Check that the company name appears next to the client. Edit the client and search for the new name to confirm that the change persisted.
