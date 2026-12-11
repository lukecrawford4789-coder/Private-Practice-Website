# Crawford Psychological Services website

A simple, fast static website: one page (`index.html`) plus a small icon (`favicon.svg`). No build step and no monthly software needed.

## Before going live

Search `index.html` for `class="ph"`. Each one is highlighted text still to confirm:

- Fees and insurance
- Office hours
- Phone number
- Professional photo
- Optional: degree, school and Florida license number

When they are all filled in, delete the yellow "Draft preview" line near the top of the page.

The contact form opens the visitor's email app with their request filled in. Before or soon after launch, consider swapping it for a HIPAA-compliant intake or booking form (most therapy EHRs, such as the one you use for notes and billing, include one you can link to).

## Hosting on Netlify from GitHub (free)

Netlify's free plan includes HTTPS. Connecting it to this GitHub repository means every change saved here updates the live site automatically.

1. Create a free account at netlify.com (choosing "Sign up with GitHub" is easiest).
2. In Netlify, click "Add new project" (or "Add new site") > "Import an existing project" > "GitHub".
3. Allow Netlify to see your GitHub account if asked, then pick `private-practice-website`.
4. On the settings screen:
   - Branch to deploy: `main`
   - Build command: leave empty
   - Publish directory: leave empty (or `.`)
5. Click "Deploy". Netlify gives you a temporary address (something like `crawford-psych.netlify.app`) to check the site.

### Updating the site later

Edit `index.html` on GitHub (open the file, click the pencil icon, then "Commit changes"). Netlify publishes the change within a minute or two. No dragging or uploading needed.

## Moving your domain

You do not have to transfer the domain to use it here. The simplest path:

1. In Netlify, open the site > "Domain management" > "Add a domain" and enter `crawfordpsychologicalservices.com`.
2. Netlify shows the DNS records to set. Log in to wherever the domain is registered today and update those records.
3. HTTPS turns on automatically once the records take effect (usually within a few hours).

Transferring the registration itself to another registrar is optional and can be done any time later.

Keep your current site running until the new one is live on the domain, and turn off the old one only after that.
