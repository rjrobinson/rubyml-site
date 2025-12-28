# Ruby ML Landing Page

Static landing page for rubyml.com, hosted on GitHub Pages.

## Setup

### 1. Create GitHub Repository

```bash
# Create a new repo named 'rubyml.com' or similar
gh repo create rubyml-site --public --source=. --remote=origin
```

Or create manually at github.com/new

### 2. Set Up Formspree (Email Collection)

1. Go to [formspree.io](https://formspree.io)
2. Sign up (free tier: 50 submissions/month)
3. Create a new form
4. Copy your form ID (looks like `xyzabcde`)
5. Replace `YOUR_FORM_ID` in `index.html`:

```html
<form action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
```

### 3. Customize Content

Edit `index.html`:
- [ ] Replace `[Your Name]` in the About section
- [ ] Add your photo (replace avatar placeholder)
- [ ] Update YouTube video links when ready
- [ ] Add your social links in footer
- [ ] Update Open Graph image URL (for social sharing)

### 4. Deploy to GitHub Pages

```bash
# Push to GitHub
git add .
git commit -m "Initial landing page"
git push origin main

# Enable GitHub Pages
# Go to: Settings > Pages > Source: main branch > /root
```

### 5. Connect Custom Domain

1. In GitHub repo settings > Pages > Custom domain: `rubyml.com`
2. Add DNS records at your registrar:

```
Type    Name    Value
A       @       185.199.108.153
A       @       185.199.109.153
A       @       185.199.110.153
A       @       185.199.111.153
CNAME   www     yourusername.github.io
```

3. Enable "Enforce HTTPS" in GitHub Pages settings

### 6. Add CNAME File

Create a `CNAME` file with your domain:

```
rubyml.com
```

## File Structure

```
landing-page/
├── index.html      # Main page
├── styles.css      # Styling
├── CNAME           # Custom domain (create this)
└── README.md       # This file
```

## Updating Content

### Add YouTube Links

When your videos are live, update the video cards:

```html
<a href="https://youtube.com/watch?v=VIDEO_ID" class="video-link">Watch on YouTube →</a>
```

### Track Signups

Formspree dashboard shows all submissions. Export to CSV anytime.

For more analytics, consider:
- [Simple Analytics](https://simpleanalytics.com) - Privacy-friendly
- [Plausible](https://plausible.io) - Privacy-friendly
- [Fathom](https://usefathom.com) - Privacy-friendly

## Optional Enhancements

### Add Social Preview Image

Create a 1200x630px image and add to `index.html`:

```html
<meta property="og:image" content="https://rubyml.com/social.png">
```

### Add Favicon

Replace the emoji favicon with a proper `.ico` or `.png`:

```html
<link rel="icon" href="/favicon.ico">
```

### Upgrade Email (When You Scale)

When you hit 50+ signups/month:
- [ConvertKit](https://convertkit.com) - Free up to 1,000 subscribers
- [Buttondown](https://buttondown.email) - Simple, developer-friendly
- [Mailchimp](https://mailchimp.com) - Free up to 500 contacts
