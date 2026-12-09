# Tasks: a client-side to-do app

A single-page app with no build step and no dependencies.
Everything lives in `index.html` (HTML, CSS and JavaScript).

## Run locally
Open `index.html` in a browser. For the sign-in hashing to work, serve it over
http://localhost or https (Web Crypto needs a secure context):

    python3 -m http.server 8080      # then visit http://localhost:8080

## Host it
Upload the contents of this folder to any static host:
- Netlify: drag the folder onto app.netlify.com/drop
- Vercel: `npx vercel` in this folder
- GitHub Pages: push to a repo, then Settings > Pages
- Cloudflare Pages, S3 + CloudFront, Nginx or Apache also work

The site must be served over HTTPS (all of the above do this by default).

## Good to know
- Accounts and tasks are stored in the visitor's own browser (localStorage).
  They are not shared across devices and there is no password reset.
- Passwords are salted and hashed with PBKDF2, but this is not server-grade
  security. For real accounts, add a backend and replace the auth functions
  (`submitAuth`, `signIn`, `signOut`) and the `commit()` storage call.
- Fonts load from Google Fonts. If it is blocked, the app falls back to system fonts.
