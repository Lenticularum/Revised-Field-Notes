# Field Notes — Photography & Journal Site

A free, static site (no build step, no framework) built for Cloudflare Pages.
Editorial layout — asymmetric photo plates, drop caps, quiet typography —
in a dark, celestial color scheme. Includes a homepage with a featured
gallery and journal preview, a full journal section with a
copy-paste-ready post template (supports up to 5 photos per post), and a
**password-protected client gallery** section powered by Cloudflare Access.

```
site/
├── index.html                   ← homepage
├── journal/
│   ├── index.html               ← journal listing
│   └── why-a-test-roll.html     ← post template — duplicate this for every new post
├── clients/
│   └── index.html               ← private client gallery (this is the gated page)
└── assets/
    └── css/
        └── style.css             ← shared styles for every page — edit once, updates everywhere
```

---

## 1. The color scheme

Every color on the site is a CSS variable, defined once at the top of
`assets/css/style.css`:

```css
:root{
  --void:#05060A;      /* deepest background — nav, hero, footer, client gallery */
  --shadow:#11141F;     /* primary section background */
  --dusk:#1A1E2C;        /* alternating section background, slightly lighter */
  --ink:#E7E5EC;          /* main text color */
  --muted:#9C9CB2;        /* secondary/caption text */
  --line:#2B2F40;          /* hairline dividers */
  --accent:#8B93C4;         /* links, index numbers, dates */
  --accent-soft:#B9C2E8;     /* hover states, emphasis, italics */
}
```

To adjust the mood, change these ten values — nothing else in the file
needs to be touched, since every rule below references these variables
rather than hardcoded colors. Want it warmer, cooler, higher-contrast?
Just edit the hex codes here.

The photo placeholders (`.pg1` through `.pg6` in the stylesheet) are
separate gradients meant to evoke a nebula/night-sky palette — replace
them with real photos and these become irrelevant.

---

## 2. Customize the content

Everything is plain HTML — no build tools, no npm, no compiling. Open any
file in a text editor and edit directly.

**Things to change before launch:**
- Your name/brand: search each file for `Field Notes` and replace it
- Contact info: search for `hello@yourdomain.com` in the `<footer>` of each page
- Photos: each placeholder is a `<div class="plate pg1">` (or `pg2`
  through `pg6`) using a CSS gradient as a stand-in. Replace with a real
  image once you have one:
  ```html
  <!-- before -->
  <div class="plate pg1"></div>

  <!-- after -->
  <img class="plate" src="/assets/images/frame-036.jpg" alt="Sunland Park at sunrise">
  ```
  Create an `assets/images/` folder and drop your photos there. Keep file
  sizes reasonable (compress large photos — TinyPNG or Squoosh, both free)
  so pages load quickly.

**To preview locally** before uploading anywhere, just double-click
`index.html` to open it in your browser. Since there's no build step, what
you see is exactly what will be live.

---

## 3. Writing a new journal post (with photos)

Duplicating never overwrites anything — each copy is a fully independent
file, and the original stays live at its own URL.

1. Copy `journal/why-a-test-roll.html`, rename it (e.g.
   `journal/blue-hour-franklins.html`)
2. Edit the `<title>`, `<h1>`, and date/read-time in `.meta`
3. Replace the placeholder image `<div>`s with real `<img>` tags as shown
   above. The template is laid out to comfortably hold **up to 5 photos**:
   - One lead image right after the opening paragraph
   - A row of 2–3 supporting images side by side (`.gallery-row`) —
     delete a `<div>` from the row if you only have 2, not 3
   - An optional closing image — delete the whole block if you don't want one
4. Add a new entry to the list in `journal/index.html`:
   ```html
   <a href="/journal/blue-hour-franklins.html" class="j-row reveal">
     <h4>Chasing blue hour on the Franklins</h4>
     <span class="j-date">Jun 22, 2026</span>
   </a>
   ```
5. Optionally, swap it into the featured post slot on the homepage
   (`index.html`, the `.journal-feature` block)

That's the entire workflow — no CSS, no layout code, just your text and
photos dropped into the existing structure.

---

## 4. Get the project into GitHub (recommended)

You *can* upload the folder directly to Cloudflare Pages without Git, but
connecting a GitHub repo means every future edit auto-deploys — you just
save a file and push, and the live site updates in under a minute.

1. Create a free GitHub account at [github.com](https://github.com) if you
   don't have one
2. Create a new repository (e.g. `field-notes-site`) — keep it private if
   you'd rather the source not be public
3. Upload the `site/` folder's contents to that repo (GitHub's web
   interface lets you drag-and-drop files directly, no command line needed —
   look for "Add file → Upload files" on the repo page)

If you're comfortable with the command line instead:
```bash
cd path/to/site
git init
git add .
git commit -m "Initial site"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/field-notes-site.git
git push -u origin main
```

---

## 5. Deploy to Cloudflare Pages

1. Log into the [Cloudflare dashboard](https://dash.cloudflare.com)
2. In the sidebar, go to **Workers & Pages** → **Create** → **Pages**
3. Choose **Connect to Git**, authorize GitHub, and select your repository
   - (No GitHub? Choose **Direct Upload** instead and drag the `site` folder
     in — you'll just need to re-upload manually for future changes)
4. Build settings: leave **Build command** blank and set **Build output
   directory** to `/` (this is a static site — nothing to build)
5. Click **Save and Deploy** — Cloudflare gives you a free
   `yourproject.pages.dev` URL within a minute or two

---

## 6. Connect your existing domain

Since your domain is already registered through Cloudflare, this step is
short:

1. In your new Pages project, go to **Custom domains** → **Set up a domain**
2. Enter your domain (e.g. `yourdomain.com`, and add `www.yourdomain.com` as
   a second custom domain if you want both to work)
3. Because the domain already lives in the same Cloudflare account, DNS
   records are added automatically — no manual DNS editing required
4. Wait a few minutes for the certificate to issue; your site will then be
   live at your real domain over HTTPS

---

## 7. Password-protect the client gallery (Cloudflare Access)

**Important:** don't rely on a JavaScript password prompt for this — anyone
can view the page's source code and bypass it instantly, or Google can still
index and show its content. Cloudflare Access checks identity *before the
page ever loads*, which is real protection, and it's free for up to 50 users.

1. In the Cloudflare dashboard, go to **Zero Trust** (left sidebar; free
   plan covers this) — you'll be asked to name your team on first use, any
   name works
2. Go to **Access → Applications → Add an application → Self-hosted**
3. **Application name:** `Client Galleries`
4. **Session duration:** how long someone stays logged in (e.g. 24 hours or
   1 week — your choice)
5. **Application domain:** enter your domain and set the path to `/clients/*`
   so only that section is gated (the rest of your site stays public)
6. Under **Policies**, click **Add a policy**:
   - **Policy name:** `Clients`
   - **Action:** Allow
   - **Configure rules → Selector:** choose **Emails** and list the specific
     client email addresses you want to let in, *or* choose **Everyone** if
     you'd rather anyone with the link can request a one-time code (still
     private — the link itself isn't guessable, but this is looser than
     naming specific emails)
7. Save. That's it — no plugin, no password to manage or leak.

**How it works for your client:** they visit `yourdomain.com/clients/`,
enter their email, and Cloudflare emails them a one-time 6-digit code (or a
magic link). They enter it once and they're in for the session length you
set. Nothing to remember, nothing for you to hand out or reset.

**To add or remove a client:** go back to that policy in Zero Trust and
edit the email list — no site redeploy needed, changes apply immediately.

---

## 8. Ongoing updates

- **With GitHub connected:** edit files locally (or right in GitHub's web
  editor), commit/push, and Cloudflare Pages redeploys automatically
- **With Direct Upload:** re-drag the updated folder into the Pages project
  whenever you make changes
- **Access policy changes** (adding/removing a client) happen instantly in
  Zero Trust and don't require a redeploy at all

---

## Cost summary

| Item | Cost |
|---|---|
| Domain renewal (Cloudflare) | Whatever your registrar charges — the only recurring cost |
| Cloudflare Pages hosting | Free |
| Cloudflare Access (up to 50 users) | Free |
| GitHub repo | Free |
| Fonts (Google Fonts) | Free |

Everything above the domain itself stays free at this scale.
