tcwrx.com — Tracey Copeland
============================

FILES IN THIS FOLDER
--------------------
index.html       Home / landing page (hero, preview of every section)
about.html      Full bio, physical stats, training & skills
headshots.html  Photo gallery
reel.html       Embedded YouTube demo reel + highlights
credits.html    Full résumé (Film & TV, Commercial, Training, Other)
my-work.html    Links out to Torqweb and Kinetiweb
contact.html    Contact form + direct info
styles.css      Shared stylesheet (all pages use this)

HOW TO LAUNCH tcwrx.com
-----------------------
Option 1 — Netlify (easiest, free, HTTPS included)
  1. Go to https://app.netlify.com/drop
  2. Drag this entire folder onto the page
  3. You'll get a live URL in seconds (e.g. random-name.netlify.app)
  4. In Netlify site settings, add your custom domain: tcwrx.com
  5. Update your domain's DNS to point to Netlify (they give you the values)

Option 2 — GitHub Pages (free)
  1. Create a new repo named "tcwrx.com" on GitHub
  2. Upload all these files to the repo
  3. Settings → Pages → Source: main branch, root folder
  4. Add CNAME file with "tcwrx.com" inside
  5. Point your DNS A records to GitHub Pages IPs

Option 3 — Any web host (cPanel, Bluehost, GoDaddy, etc.)
  1. Log in to your host's file manager
  2. Upload all these files to the public_html folder
  3. Done — visiting tcwrx.com will show index.html

WHAT TO REPLACE BEFORE GOING LIVE
---------------------------------
1. Headshot images
   - The gallery tiles are currently colored gradients as placeholders
   - Create a folder called "images/" inside this folder
   - Drop your JPG/PNG headshots in there
   - In headshots.html (and index.html), swap <div class="shot">...</div>
     for <img src="images/yourfile.jpg" class="shot" alt="Description">

2. Portrait on the home hero
   - The dark portrait block in index.html is a placeholder
   - Replace <div class="portrait"><em>Headshot</em></div> with:
     <img src="images/hero-portrait.jpg" class="portrait" alt="Tracey Copeland">

3. Torqweb / Kinetiweb descriptions
   - In my-work.html and index.html, the short venture blurbs say
     "Companion venture. Visit the site for the full story." — swap those
     for a real one-sentence description of each business.

4. Contact form
   - Right now the form opens the user's email client (mailto:)
   - For a proper submission form, sign up at https://formspree.io (free tier)
     and paste your form ID into the <form action="..."> attribute in contact.html

That's it. Questions on deploying — let me know.
