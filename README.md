# Rekap Reimburse

A web app for recording company expense reimbursements, built with Next.js, Neon Postgres, Brevo SMTP and PDF export.

## Features

- **User registration** (name, email, password) with **email verification** through Brevo SMTP.
- **Login**. The user's name is recorded on every entry automatically.
- **Step-by-step reimbursement form**:
  1. Type the project name (with suggestions from earlier projects)
  2. Choose a category: **Operasional** (operational) or **Material**
  3. Add items with a name and price (up to 10). Use a separate photo for each item, or **one receipt photo for all items**.
- Photos are compressed in the browser (up to 1280 px, JPEG) and stored in Neon.
- **Receipt reading (OCR)** in the browser with Tesseract.js (Indonesian and English), with no API key. Results are editable and are never saved automatically.
- **Quantity, unit price and total**, with the total recalculated on the server. Quantities support up to 3 decimal places, and rupiah amounts are rounded to whole numbers.
- **Purchase date (DD/MM/YY)** filled in by OCR when the field is empty, editable, and validated on the server. It is stored separately from the entry date.
- **History** of the user's own entries.
- **Admin**:
  - View all entries, filtered by person, project, category and date range
  - **Summary per person**: item count, subtotals per category and total, with a PDF export for one person
  - Delete one or several items after confirmation, including their photos
  - **PDF export** with a summary table, subtotals, the total and the receipt photos. Active filters apply.

## Structure

```
app/
  login, register          authentication pages
  dashboard                reimbursement form and user history
  admin                    all entries and export (admin only)
  api/auth/*               register, verify, resend, login, logout
  api/reimburse            GET list, POST entry; [id] DELETE
  api/photo/[id]           show a photo (owner or admin)
  api/export               PDF file (admin)
lib/                       db (Neon), schema, session (JWT), email (Brevo SMTP)
middleware.js              protects /dashboard and /admin
```

The database tables and the admin account are created **automatically** on the first request. Set `ADMIN_EMAIL` and `ADMIN_PASSWORD` before then.

## Run locally

```bash
npm install
cp .env.example .env.local   # then fill in the values
npm run db:setup             # optional: create the tables and the admin account
npm run dev
```

Open http://localhost:3000

## Deploy to Vercel

1. **Neon**: create a project at https://console.neon.tech and copy the *pooled connection string*, or add the Neon integration from the Vercel Marketplace, which sets `DATABASE_URL` for you.
2. **Brevo**: open **SMTP & API → SMTP** at https://app.brevo.com. Copy the **SMTP login** and create an **SMTP key** (not an API key or your account password). Verify the sender address before sending email.
3. Push the project to GitHub, then choose **Add New → Project** in Vercel and import the repository.
4. Under **Settings → Environment Variables**, set the variables listed in [.env.example](.env.example). Never commit real values.
5. Deploy.

Generate `SESSION_SECRET` with:

```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

## Notes

- **OCR accuracy**: handwriting, ruled tables, shadows and blurred or tilted photos are often read poorly. Check every draft. Ambiguous amounts are not guessed.
- **OCR area and clarity**: for a shared receipt photo, you can crop the area, straighten it and choose original color, contrast or black and white, with a preview. The stored receipt photo is not cropped.
- **OCR files**: `predev` and `prebuild` copy the worker, WASM and models to `public/ocr/`. No extra environment variables are needed.
- **Groq AI (optional)**: set `GROQ_API_KEY` and `GROQ_MODEL` to enable handwriting recognition for shared receipt photos. The photo area is sent to Groq through a login-only endpoint, and the key stays on the server.
  - Limits: 3 MB per photo; 2 requests per minute and 20 per day for each account; 5 per minute and 100 per day for the whole site. Failed attempts count.
  - Connection errors and HTTP 500, 502, 503 and 504 are retried, up to 3 attempts within 45 seconds. HTTP 429 is not retried.
  - Unclear fields stay empty. Check every draft before saving.
- `ADMIN_PASSWORD` is only used when the admin account is first created. To change it later, update it in the database.
- Photos take about 150–300 KB each, so the Neon free tier (0.5 GB) holds roughly 2,000 photos.
- Vercel limits request bodies to 4.5 MB, which is why each submission is limited to 10 items.
- The PDF includes every photo that matches the filters. For large data sets, filter by project or date.
- Vercel Hobby is for personal, non-commercial use only.
