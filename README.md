# Everything Media — website

Static site. No framework. No build step. Drop it on any host.

---

## What's in this folder

```
everything-media/
├── index.html            the site
├── style.css             the design system
├── script.js             the motion + form
├── vercel.json           hosting headers
├── README.md             this file
└── midjourney-prompts.md separate file with Midjourney prompts
                            for generating the visual assets
```

---

## Deploy to Vercel — the exact steps (no terminal needed)

You want it on **everythingmedia.co.in** via Vercel. Here's the full path, click by click. You need two things: a GitHub account (free) and a Vercel account (free). Both take 60 seconds to sign up for.

### Step 1 — Put the files on GitHub

1. Go to **github.com** → click **Sign up** if you don't have an account
2. Once signed in, click the green **New** button (top-left corner), or go to **github.com/new**
3. Repository name: `everything-media`
4. Leave it set to **Public**
5. Check the box that says **"Add a README file"**
6. Click **Create repository**
7. Now you're on your repo page. Near the top of the file list, click **Add file** → **Upload files**
8. **Drag all 6 files** from this `everything-media` folder into the browser window
   - (`index.html`, `style.css`, `script.js`, `vercel.json`, `README.md`, `midjourney-prompts.md`)
   - It's OK to leave `README.md` out if GitHub already created one — just skip it, or replace the existing one
9. Scroll down, click the green **Commit changes** button

Your files are now on GitHub. You can close this tab.

### Step 2 — Deploy via Vercel

1. Go to **vercel.com** → click **Sign Up**
2. Choose **Continue with GitHub** (this links your GitHub to Vercel automatically)
3. Allow access when it asks
4. On the dashboard, click **Add New...** (top right) → **Project**
5. You'll see your GitHub repositories listed. Find `everything-media` and click **Import**
6. On the next screen, **don't change anything**. Just scroll down and click **Deploy**
7. Wait ~40 seconds. Vercel will show a celebration animation when it's live
8. Click **Continue to Dashboard** or the preview image

You now have a live URL like `everything-media.vercel.app`. That's your site on the internet.

### Step 3 — Connect your domain (`everythingmedia.co.in`)

1. On your project page in Vercel, click **Settings** (top menu) → **Domains** (left sidebar)
2. Type `everythingmedia.co.in` in the input box → click **Add**
3. Vercel will show you DNS records to add. You'll see one of two options:
   - **A record:** host `@` → value `76.76.21.21`
   - **CNAME record:** host `www` → value `cname.vercel-dns.com`
4. Log into wherever you bought the domain (GoDaddy, Hostinger, BigRock, Namecheap, etc.)
5. Find **DNS settings** or **DNS Management** for your domain
6. Add the two records Vercel showed you, exactly as displayed
7. Save. Go back to Vercel and click **Refresh** next to your domain
8. Wait. DNS can take anywhere from 10 minutes to 24 hours (usually faster). Vercel auto-provisions HTTPS the moment DNS resolves

When it's live: your site loads at `https://everythingmedia.co.in`. Done.

---

## How to update the site later

Every time you want to change something — new project, new copy, a typo fix:

1. Go to your GitHub repo: `github.com/your-username/everything-media`
2. Click on the file you want to edit (e.g., `index.html`)
3. Click the **pencil icon** (top right of the file view) to edit in the browser
4. Make your changes → scroll down → click **Commit changes**
5. Vercel auto-detects the commit and redeploys in 30 seconds. Your site is updated.

No code editor, no terminal, no command line. All in the browser.

---

## Replacing the placeholder images

All hero stills and work tile images currently use Unsplash placeholder URLs. When you generate or upload your own:

### For the hero slideshow (6 cinematic stills)
1. Use the prompts in `midjourney-prompts.md` to generate images in Midjourney
2. Upload them somewhere permanent: a GitHub folder (create `images/` inside your repo and upload there), or Cloudinary, or imgix, or similar
3. In `index.html`, find each `<div class="hero-still"` and replace the `background-image: url('...')` with your image URL
4. Update the `data-meta` attribute with real camera info if you want (e.g., `"01 · 35mm · f/1.8"`)

### For the work tiles
1. Find each `<img src="..."` inside the `#work` section
2. Replace each URL with your project's hero still or a frame from the video
3. Recommended dimensions:
   - Full-width hero tile (JioStar): 2400×1030 px (21:9)
   - Half / third tiles: 1600×900 px (16:9)

### For YouTube video links on work tiles (when you have them)
Currently each tile links to `#` (a placeholder). To make a tile link to a YouTube video or a case study page:
1. In `index.html`, find the tile's outer `<a href="#"`
2. Change `#` to your YouTube URL, e.g., `https://www.youtube.com/watch?v=xxxxx`
3. Add `target="_blank"` so it opens in a new tab: `<a href="https://..." target="_blank" class="work-tile ...">`

---

## Form — how it works now and how to upgrade it

**Right now:** the form opens the visitor's email client pre-filled, addressed to `hello@everythingmedia.co.in`. Works the moment your site is live. No backend needed.

**When you want real form submissions to land in an inbox/dashboard:** the fastest path is Formspree.

1. Sign up at **formspree.io** (free tier is fine)
2. Create a new form, copy its endpoint URL (looks like `https://formspree.io/f/xabcd1234`)
3. In `index.html`, find `<form id="contact-form" class="contact-form" novalidate>` and change it to:
   ```
   <form id="contact-form" class="contact-form" novalidate action="https://formspree.io/f/xabcd1234" method="POST">
   ```
4. In `script.js`, find the `submitForm` function. Replace its body with:
   ```js
   const res = await fetch(form.action, {
       method: 'POST',
       headers: { 'Accept': 'application/json' },
       body: new FormData(form)
   });
   return { ok: res.ok };
   ```
5. Commit your changes on GitHub. Vercel auto-redeploys.

Now every submission lands in your Formspree dashboard and forwards to your email.

---

## What the design is doing

- **Typography:** Fraunces (display serif, with SOFT and WONK variable axes activated for editorial character) + JetBrains Mono (UI labels, annotations, timecodes). Both free from Google Fonts.
- **Color:** cinema black `#0A0A0B` base, bone white `#EDEAE3` type, grease-pencil red `#B8412F` as the single accent — used only in a few places for scarcity.
- **Cursor:** four L-brackets forming a viewfinder crop. Expands on hoverable work tiles.
- **Hero:** stills hard-cut between each other with a 1-frame white flash, like a film edit. Lens metadata in the corner updates per frame.
- **Nav:** live timecode that updates as you scroll the page, like a video scrubber.
- **Work tiles:** on hover, a hand-drawn red ellipse traces around the active tile — the grease-pencil circle that marks "the take that made the cut."
- **Grain:** subtle film grain overlay, ~6.5% opacity, shifting every few seconds — photochemical texture instead of digital flatness.

---

## Browser support

Chrome, Safari, Firefox, Edge — current versions.

---

## Credits

Built by Manish Verma Kumawat with Claude (Anthropic).
Everything Media, 2026.
