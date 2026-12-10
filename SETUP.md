# Running the Blog API

This repository is an Express/TypeScript backend API. It does not contain a frontend. MongoDB must be reachable before the HTTP server starts.

## What you need to provide

| Item | When needed | What to supply |
| --- | --- | --- |
| Node.js and npm | Always | Use Node.js 24 LTS, or a compatible Node.js 22 version (22.12.0 or later). The installed jsdom dependency does not support Node.js 16. |
| MongoDB | Always | A running local MongoDB server or an Atlas cluster, plus its connection string in `MONGO_URI`. |
| Two JWT secrets | Authentication | Generate two different random values and replace both placeholders in `.env`. |
| Cloudinary account | Blog images | Your cloud name, API key, and API secret. Blog creation requires a banner image. |
| Admin email | Admin signup and blog management | Put your registration email in `WHITELIST_ADMIN_MAILS`, then register with `"role": "admin"`. This setting does not create an account or promote an existing user. |
| Frontend origins | Browser access outside development | Set `WHITELIST_ORIGINS` to your frontend URL(s), separated by commas. |
| Better Stack Logs (Logtail) source | Production only | Source token and ingesting hostname. Local development uses console logging and needs no Logtail account. |

No Redis, email provider, payment provider, or separate frontend build is required by this backend. Postman, curl, or PowerShell can call the API directly.

## 1. Activate Node.js

During inspection, `node` and `npm` reported that no active Node.js version was configured. Your nvm installation listed Node.js `22.21.1`, which meets the project's dependency requirements. You can activate it:

```powershell
nvm use 22.21.1
node --version
npm --version
```

Alternatively, install Node.js 24 LTS from <https://nodejs.org/en/download/>. Reopen your terminal if necessary. These commands must show actual version numbers before continuing.

## 2. Install dependencies and create your environment file

```powershell
Set-Location 'C:\DevProjects\NODE_REST_API\Mastery-REST-API-Development'
npm ci
Copy-Item .env.example .env
```

Copy the template only when creating `.env` for the first time; preserve your existing `.env` if you have one. Edit `.env` in this project directory. It is already excluded from Git; `.env.example` contains no real credentials.

Generate one JWT secret with:

```powershell
node -e "console.log(require('node:crypto').randomBytes(64).toString('hex'))"
```

Run that command twice. Paste one result into `JWT_ACCESS_SECRET` and the other into `JWT_REFRESH_SECRET`. Keep `ACCESS_TOKEN_EXPIRES=15m` and `REFRESH_TOKEN_EXPIRES=7d` unless you want different lifetimes.

## 3. Set up MongoDB

Choose one option:

- **Local:** Install and start MongoDB Community Server. Keep `MONGO_URI=mongodb://127.0.0.1:27017/blog-db` if using the default port without authentication. MongoDB Compass is a database client; it does not replace the MongoDB server.
- **Atlas:** Create a cluster and database user, allow your machine's IP in the cluster's network access settings, and copy the driver's connection string into `MONGO_URI`. Replace its username/password placeholders. URL-encode special characters in the password.

The code explicitly selects database `blog-db` in `src/lib/mongoose.ts`, even if your URI names another database. Change that source setting if you want a different database name. There is no migration or seed command; Mongoose creates collections/indexes as needed when the app uses them.

## 4. Configure the features you want to use

For basic local startup and authentication, Cloudinary and Logtail values can stay blank.

For blog management, fill in all three `CLOUDINARY_*` values and add your email to `WHITELIST_ADMIN_MAILS` before registering an admin. Image uploads use multipart field `banner_image`; supported formats are JPG/JPEG, PNG, and WebP, with a 2 MB limit.

`WHITELIST_ORIGINS` accepts comma-separated origins such as `http://localhost:5173,https://your-frontend.example`. Development currently permits all origins. Browser refresh-token integration also needs attention to the existing CORS/cookie configuration: CORS does not currently enable credentials, and refresh cookies use `SameSite=Strict`. Postman or a same-origin client is the simplest way to test the full auth flow initially.

## 5. Check and start

```powershell
npx tsc --noEmit
npm run dev
```

Wait for the database connection success message and `Server Running: http://localhost:3000`. In a second terminal:

```powershell
Invoke-RestMethod -Uri 'http://localhost:3000/api/v1/'
```

The health response should include `message: API is Live` and `status: ok`. The health URL is `/api/v1/`, not `/`.

To register a normal user, replace the example values:

```powershell
$registration = @{
  email = 'you@example.com'
  password = 'replace-with-your-own-password'
  role = 'user'
} | ConvertTo-Json

Invoke-RestMethod -Method Post `
  -Uri 'http://localhost:3000/api/v1/auth/register' `
  -ContentType 'application/json' `
  -Body $registration
```

Passwords need at least 8 characters. For an admin, set `role = 'admin'` and use an email listed in `WHITELIST_ADMIN_MAILS`. Protected routes need the returned access token in `Authorization: Bearer <accessToken>`. Refresh/logout flows also use the refresh-token cookie; preserve cookies in your HTTP client.

Restart the development server after changing `.env`: nodemon currently watches only `src` TypeScript files. Use Ctrl+C to stop the server.

## Production considerations

To build and run compiled JavaScript:

```powershell
npm run build
npm start
```

The build runs `tsc && tsc-alias`: TypeScript emits JavaScript into `dist`, then `tsc-alias` rewrites `@/` imports to relative paths that Node.js can resolve. The `paths` setting in `tsconfig.json` helps TypeScript find source files; it does not rewrite emitted imports by itself. Keep using `npm run build` instead of plain `npx tsc` when preparing to run the compiled app.

Build with development dependencies installed, since TypeScript and `tsc-alias` are build tools. A deployment runtime only needs `dist`, the production dependencies (`npm ci --omit=dev`), and its environment settings. Run `npm start` from the project directory so dotenv can find `.env` if you use a file for those settings. `npm start` uses the configured `NODE_ENV`; it does not set production mode automatically.

With `NODE_ENV=production`, supply real Logtail credentials, configure your production origins, and use HTTPS because refresh-token cookies are marked secure. Keep secrets out of source control.

## Setup corrections made during inspection

- Removed `ignoreDeprecations: "6.0"`, which causes TS5103 with this project's installed TypeScript 5.8.3.
- Made CORS origins and allowed admin emails read from `.env`. An empty admin allowlist disables admin registration; the old hardcoded addresses are no longer used.
- Made Logtail initialization and flushing production-only, allowing development without a remote logging account. Production log ingestion uses HTTPS.

Validation passed using the installed Node.js 22.21.1 executable: TypeScript checking, loading all v1 routes without Logtail credentials, coverage of all 15 environment variables in the template, allowlist parsing, and production logger configuration checks. No remote logs were sent during these checks.

Actual MongoDB connectivity, authentication, and Cloudinary/Logtail credentials must be checked after you supply the settings above.
