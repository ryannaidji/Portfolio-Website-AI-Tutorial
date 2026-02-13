# How I Built My Portfolio Website Using Only AI Tools

A tutorial on how I built and deployed a full portfolio website without writing a single line of code by hand. The entire process uses two AI tools and a free hosting service.

**Total time: under 2 hours. Zero coding experience required.**

---

## Why Use AI to Build Your Portfolio?

- **No coding needed.** You describe what you want in plain English. The AI generates everything.
- **Professional result.** The output looks like it was built by a developer, because it was built by one (an AI one).
- **Full control.** You own every file. No website builder lock-in, no monthly fees, no templates with someone else's branding.
- **Free hosting.** GitHub Pages hosts your site for free with a clean URL.
- **Easy to update.** Fill in a simple text file with your info, ask the AI to apply it, done.
- **Reproducible.** Anyone can follow these exact steps and get their own portfolio live today.

---

## What You Need

| Tool | What it does | Cost |
|------|-------------|------|
| [Stitch](https://stitch.withgoogle.com/) | You describe a design, it generates a complete webpage | Free |
| [Claude Code](https://claude.ai/claude-code) | You give instructions in English, it writes and edits code across multiple files | Requires a Claude subscription |
| [GitHub Pages](https://pages.github.com/) | Hosts your website for free from a GitHub repository | Free |

---

## Step 1 — Generate Your Design with Stitch

Stitch is an AI tool that turns a text description into a full webpage.

1. Go to [stitch.withgoogle.com](https://stitch.withgoogle.com/)
2. Describe the portfolio you want. For example:

> "Create a portfolio website for an AI/ML developer. Use a bold brutalist style with thick black borders, sharp box shadows, and no rounded corners. Use a red accent color. Include sections for: hero with name, metrics bar, skills, project cards, education timeline, contact section, and footer."

3. Stitch generates a complete `.html` file with everything included
4. Iterate. If you don't like something, tell Stitch to change it. Keep refining until you're happy with the look
5. Download the file (e.g., `my_portfolio.html`)

**What you get:** A single HTML file that works in any browser. Open it and you'll see your full portfolio design.

---

## Step 2 — Set Up Your Project Folder

Create a folder on your computer and put your files in it:

```
my-portfolio/
├── my_portfolio.html       <-- the file from Stitch
└── img/
    └── pp.jpg          <-- your profile photo
```

That's it. Two files to start.

---

## Step 3 — Turn It Into a Real Website with Claude Code

The Stitch file is one big page. A real portfolio needs multiple pages (About, Projects, Contact, etc.), a working navigation menu, and mobile support. Claude Code handles all of this.

1. Open Claude Code in your project folder
2. Tell it about your Stitch file:

> "@my_portfolio.html is my design template. Split this into separate pages: Home, About, Skills, Projects, Articles, Publications, and Contact. Keep the same style. Add a mobile hamburger menu. Create a shared style.css and script.js."

3. Claude Code will:
   - Create a `style.css` with all the shared styles
   - Create a `script.js` for the menu and scroll animations
   - Generate 7 separate HTML pages, all using the same design
   - Add a navigation bar that works on desktop and mobile
   - Highlight the current page in the menu automatically

**What you get:**

```
my-portfolio/
├── index.html          <-- Home page
├── about.html          <-- About + Education
├── skills.html         <-- Your tech stack
├── projects.html       <-- Project showcase
├── articles.html       <-- Blog posts
├── publications.html   <-- Research papers
├── contact.html        <-- Contact form + links
├── style.css           <-- Shared styles
├── script.js           <-- Shared scripts
├── my_portfolio.html   <-- Original design (keep as reference)
└── img/
    └── pp.jpg
```

---

## Step 4 — Add Your Personal Information

Instead of editing HTML files yourself, use a simple text template.

1. Ask Claude Code:

> "Create a markdown file with questions I need to answer to fill in my portfolio."

2. Claude Code creates a `MY_INFO.md` file with sections like:

```markdown
## About Me
- **Who are you in 2-3 sentences?**
- **What drives you?**

## Education
- **Degree:**
- **School:**
- **Dates:**

## Availability
- **What are you looking for?**
```

3. Open `MY_INFO.md` in any text editor and fill in your answers
4. Tell Claude Code:

> "Update my website with the info from MY_INFO.md"

5. Claude Code reads your answers and updates every page automatically: your bio, education, skills, availability status, social links, everything.

**This is the key advantage.** You never touch HTML. You just fill in a form and the AI does the rest. When you want to update something later, edit `MY_INFO.md` and ask Claude Code again.

---

## Step 5 — Deploy on GitHub Pages (Free)

GitHub Pages hosts your site for free. Here's how to set it up:

### First time setup

1. Create a [GitHub account](https://github.com/) if you don't have one
2. Install [Git](https://git-scm.com/downloads) on your computer
3. Open a terminal in your project folder and run:

```bash
git init
git add .
git commit -m "My portfolio website"
```

4. Create a repository on GitHub:
   - Go to [github.com/new](https://github.com/new)
   - Name it `your-username.github.io` (replace with your actual GitHub username)
   - Make it **Public**
   - Click **Create repository**

5. Push your files:

```bash
git remote add origin https://github.com/your-username/your-username.github.io.git
git branch -M main
git push -u origin main
```

6. Enable GitHub Pages:
   - Go to your repository on GitHub
   - Click **Settings** > **Pages**
   - Under Source, select **Deploy from a branch**
   - Select **main** branch, **/ (root)** folder
   - Click **Save**

7. Wait 1-2 minutes, then visit: `https://your-username.github.io/`

Your portfolio is live.

### Updating your site

Whenever you make changes:

```bash
git add .
git commit -m "Updated my portfolio"
git push
```

GitHub Pages updates automatically within a minute.

---

## The Complete Workflow (Summary)

```
1. Stitch        -->  Describe your design in plain English  -->  Get a styled HTML file
2. Claude Code   -->  "Split into pages, add navigation"     -->  Get a full multi-page site
3. MY_INFO.md    -->  Fill in your personal info              -->  Claude Code updates everything
4. GitHub Pages  -->  Push your files                         -->  Your site is live
```

**No coding. No design skills. No hosting costs.**

You just describe what you want, answer some questions about yourself, and push to GitHub. That's it.

---

## How to Reproduce This

1. **Fork or clone this repository** to get all the files
2. **Edit `MY_INFO.md`** with your own information
3. **Open Claude Code** and say: "Update my website with the info from MY_INFO.md"
4. **Replace `img/pp.jpg`** with your own profile photo
5. **Push to GitHub Pages** following Step 5 above

You'll have your own portfolio live in minutes.

---

## File Overview

| File | What it is |
|------|-----------|
| `index.html` | Home page with intro, stats, and links to other pages |
| `about.html` | Your bio, photo, tech stack, and education |
| `skills.html` | Your tools and technologies |
| `projects.html` | Your project showcase |
| `articles.html` | Your blog posts or tutorials |
| `publications.html` | Your research or papers |
| `contact.html` | Contact form and social links |
| `style.css` | The visual style shared across all pages |
| `script.js` | Menu behavior and scroll animations |
| `MY_INFO.md` | The template you fill in with your info |
| `my_portfolio.html` | The original Stitch design (reference only) |

## Final Result — Full Website Preview (Page by Page)

To keep this tutorial concise, all final page screenshots are available in a separate file:

 **[View full results with screenshots](./RESULTS.md)**

This includes:
- Home (`index.html`)
- About (`about.html`)
- Skills (`skills.html`)
- Projects (`projects.html`)
- Articles (`articles.html`)
- Publications (`publications.html`)
- Contact (`contact.html`)
