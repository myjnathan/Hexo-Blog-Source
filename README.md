# Hexo Blog Source

This repository contains the source code for a Hexo static blog. The blog uses the Butterfly theme and is configured for deployment on various platforms.

## Project Structure

- `_config.yml` - Main Hexo configuration
- `_config.butterfly.yml` - Butterfly theme configuration
- `source/_posts/` - Blog posts in Markdown format
- `themes/butterfly/` - Butterfly theme (git submodule)
- `scaffolds/` - Templates for new posts/pages
- `.github/workflows/` - GitHub Actions for automated deployment

## Prerequisites

Before deploying, ensure you have:

1. **Node.js** (v14 or later) and **npm** installed
2. **Git** installed
3. **Hexo CLI** installed globally: `npm install -g hexo-cli`

## Local Development

1. Clone this repository:
   ```bash
   git clone https://github.com/myjnathan/Hexo-Blog-Source.git
   cd Hexo-Blog-Source
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Initialize the Butterfly theme submodule:
   ```bash
   git submodule update --init --recursive
   ```

4. Start the local development server:
   ```bash
   hexo server
   ```
   The blog will be available at `http://localhost:4000`

5. Create new posts:
   ```bash
   hexo new "Post Title"
   ```
   Edit the generated Markdown file in `source/_posts/`

## Deployment to Various Platforms

### 1. GitHub Pages (via GitHub Actions)

This repository includes a GitHub Actions workflow (`.github/workflows/deploy.yml`) that automatically builds and deploys the blog to GitHub Pages.

**Setup:**
1. Go to your repository Settings → Pages
2. Set "Source" to "GitHub Actions"
3. The workflow will trigger on every push to the `main`/`master` branch
4. Your site will be available at `https://<username>.github.io/<repository>`

### 2. Vercel

Vercel provides automatic deployment with excellent performance for static sites.

**Steps:**
1. Sign up/login to [Vercel](https://vercel.com)
2. Click "New Project" and import this repository
3. Configure project settings:
   - **Framework Preset:** Hexo
   - **Build Command:** `npm run build` or `hexo generate`
   - **Output Directory:** `public`
4. Click "Deploy"
5. Vercel will assign a domain (e.g., `your-project.vercel.app`)

**Custom Domain:**
- In Vercel dashboard, go to Project → Settings → Domains
- Add your custom domain and follow DNS configuration instructions

### 3. Netlify

Netlify offers similar functionality with continuous deployment.

**Steps:**
1. Sign up/login to [Netlify](https://netlify.com)
2. Click "Add new site" → "Import an existing project"
3. Connect to your Git repository
4. Configure build settings:
   - **Build command:** `hexo generate`
   - **Publish directory:** `public`
5. Click "Deploy site"
6. Your site will be available at `your-site.netlify.app`

**Environment Variables (optional):**
- Add `NODE_VERSION` = `18` in Site settings → Build & deploy → Environment variables

### 4. Cloudflare Pages

Cloudflare Pages provides fast global CDN and free SSL.

**Steps:**
1. Sign up/login to [Cloudflare Pages](https://pages.cloudflare.com)
2. Click "Create a project" and connect your Git repository
3. Configure build settings:
   - **Framework preset:** Hexo
   - **Build command:** `npm run build`
   - **Build output directory:** `public`
4. Click "Save and Deploy"
5. Your site will be available at `your-project.pages.dev`

### 5. Render

Render offers free static site hosting with custom domains.

**Steps:**
1. Sign up/login to [Render](https://render.com)
2. Click "New +" → "Static Site"
3. Connect your Git repository
4. Configure:
   - **Name:** Your site name
   - **Build Command:** `npm run build`
   - **Publish Directory:** `public`
5. Click "Create Static Site"
6. Your site will be available at `your-site.onrender.com`

## Manual Deployment

If you prefer manual deployment:

1. Generate static files:
   ```bash
   hexo clean && hexo generate
   ```

2. The `public/` directory will contain all static files

3. Upload the contents of `public/` to any web hosting service:
   - Traditional web hosts (cPanel, FTP)
   - AWS S3 + CloudFront
   - Google Cloud Storage
   - Azure Static Web Apps

## Theme Customization

The blog uses the [Butterfly](https://github.com/jerryc127/hexo-theme-butterfly) theme. To customize:

1. Edit `_config.butterfly.yml` for theme-specific settings
2. For deeper customization, modify files in `themes/butterfly/`
3. Refer to the [Butterfly documentation](https://butterfly.js.org/) for detailed options

## Adding New Posts

1. Create a new Markdown file in `source/_posts/` or use:
   ```bash
   hexo new "Your Post Title"
   ```

2. Edit the front-matter (metadata at the top of the file):
   ```yaml
   ---
   title: Your Post Title
   date: 2025-12-30 12:00:00
   tags: [tag1, tag2]
   categories: category
   cover: /path/to/image.jpg
   ---
   ```

3. Write your content in Markdown below the front-matter

## Troubleshooting

### Common Issues

1. **Theme not loading properly:**
   - Ensure the Butterfly submodule is initialized: `git submodule update --init --recursive`
   - Check `_config.yml` has `theme: butterfly`

2. **Build errors:**
   - Clear cache: `hexo clean`
   - Reinstall dependencies: `rm -rf node_modules && npm install`

3. **CSS/JS not updating:**
   - Run `hexo clean` before `hexo generate`
   - Check browser cache or use incognito mode

4. **GitHub Actions deployment failing:**
   - Check Actions tab for error details
   - Ensure repository secrets are properly set (if using custom domain)

### Getting Help

- [Hexo Documentation](https://hexo.io/docs/)
- [Butterfly Theme Documentation](https://butterfly.js.org/)
- [GitHub Discussions](https://github.com/myjnathan/Hexo-Blog-Source/discussions)

## License

This blog source code is open source. The content of blog posts is subject to the author's copyright.

---

*Last updated: December 2025*
