# Noundry.org Website

This is the official website for Noundry.org - the open-source full-stack TypeScript framework.

## About

Noundry.org showcases the TypeScript/Bun/Hono version of the Noundry framework, highlighting:
- **ndts-cli**: The command-line tool for generating Noundry.ts projects
- **Features**: All the capabilities of the framework
- **Getting Started**: Quick installation and setup guides
- **Documentation**: Links to comprehensive guides

## Technology Stack

This website is built with:
- **Pure HTML**: Static HTML for simplicity and performance
- **Tailwind CSS**: Utility-first CSS framework (via CDN)
- **Alpine.js**: Lightweight JavaScript framework for reactivity
- **Google Fonts**: Inter for body text, JetBrains Mono for code

## Local Development

To view the site locally:

1. Open `index.html` directly in a browser, OR
2. Use a simple HTTP server:

```bash
# Using Python
python -m http.server 8000

# Using Node.js
npx serve .

# Using Bun
bunx serve .
```

Then navigate to `http://localhost:8000`

## Deployment

This site can be deployed to any static hosting service:

- **Cloudflare Pages**: Drag and drop the `site` folder
- **Netlify**: Connect GitHub repo or drag and drop
- **Vercel**: Deploy via CLI or GitHub integration
- **GitHub Pages**: Push to `gh-pages` branch
- **AWS S3**: Upload to S3 bucket with static hosting enabled

## Design Philosophy

The site follows these design principles:

1. **Clean and Modern**: Gradient backgrounds, card-based layouts, smooth transitions
2. **Fast Loading**: Minimal dependencies, CDN-based assets
3. **Mobile Responsive**: Tailwind's responsive utilities ensure mobile-first design
4. **Interactive**: Alpine.js provides lightweight interactivity (tabs, mobile menu, copy buttons)
5. **Accessible**: Semantic HTML, proper heading hierarchy, ARIA labels

## Structure

```
site/
├── index.html          # Main homepage
├── README.md          # This file
└── assets/            # Future: images, icons, etc.
```

## Customization

To customize the site:

1. **Colors**: Modify the Tailwind config in the `<script>` tag in `index.html`
2. **Fonts**: Change the Google Fonts import in the `<style>` section
3. **Content**: Edit the HTML sections directly
4. **Components**: Use Alpine.js `x-data` for interactive components

## License

MIT License - Same as the Noundry.ts framework

## Links

- **Framework Repo**: https://github.com/noundry/ndts
- **NPM Package**: https://www.npmjs.com/package/@noundryfx/ndts-cli
- **Sister Site**: https://noundry.com (C#/.NET version)
