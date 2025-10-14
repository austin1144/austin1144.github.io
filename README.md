# Austin Kuo - AI & Machine Learning Portfolio

Professional portfolio website showcasing AI/ML expertise and freelance services.

🌐 **Live Site**: https://austin1144.github.io

## Features

- Professional landing page with hero section
- Detailed experience showcase (TSMC, Zurich Insurance, OPENLANE)
- Comprehensive services page for AI freelancing
- Project portfolio with case studies
- Contact page with form integration
- Responsive design for all devices
- Custom styling with modern UI/UX
- SEO optimized

## Quick Start

### 1. Add Your Images

Upload the following images to complete your site:

**Profile Photo**
- Location: `assets/images/profile.jpg`
- Size: 400x400px (square)
- Your professional headshot

**Company Logos**
- `assets/images/logos/tsmc-logo.png`
- `assets/images/logos/zurich-logo.png`
- `assets/images/logos/openlane-logo.png`

See `assets/images/README.md` for detailed instructions on where to find these logos.

### 2. Update Your Information

Edit these files to customize your content:

**`_config.yml`** - Update:
- Your email address
- LinkedIn profile URL
- GitHub username (already set)
- Any other personal information

**`index.md`** - Update:
- Your elevator pitch
- Skills and competencies
- Social media links at bottom

**`experience.md`** - Add:
- Your specific dates for each position
- Detailed achievements and metrics
- Your degree and education details

**`contact.md`** - Update:
- Your location and timezone
- Email address (multiple places)
- LinkedIn URL
- Set up Formspree for contact form (see below)

### 3. Set Up Contact Form (Optional)

To enable the contact form on your site:

1. Go to [Formspree.io](https://formspree.io) and create a free account
2. Create a new form and get your form ID
3. Edit `contact.md` and replace `YOUR_FORM_ID` with your actual form ID
4. Test the form to ensure it works

Alternatively, you can remove the form and just use email/LinkedIn contact methods.

### 4. Deploy to GitHub Pages

Your site is already set up for GitHub Pages! Just:

1. Commit and push all changes:
   ```bash
   git add .
   git commit -m "Complete portfolio website setup"
   git push origin main
   ```

2. Enable GitHub Pages:
   - Go to your repository settings
   - Navigate to "Pages" section
   - Source: Deploy from `main` branch
   - Select `/ (root)` folder
   - Click Save

3. Your site will be live at `https://austin1144.github.io` in a few minutes!

## Site Structure

```
.
├── _config.yml           # Site configuration
├── index.md              # Home page
├── experience.md         # Work experience
├── services.md           # AI freelance services
├── projects.md           # Portfolio projects
├── contact.md            # Contact information
├── assets/
│   ├── css/
│   │   └── style.scss    # Custom styling
│   └── images/
│       ├── profile.jpg   # Your photo (add this)
│       └── logos/        # Company logos (add these)
└── README.md             # This file
```

## Customization Guide

### Colors

Edit `assets/css/style.scss` to change colors:
- Primary blue: `#0366d6`
- Success green: `#28a745`
- Background: `#f6f8fa`
- Text: `#24292e`

### Navigation

Edit `_config.yml` under the `navigation:` section to add/remove pages.

### Content

All content is in Markdown format (`.md` files). Simply edit these files to update your content.

### Theme

This site uses the GitHub Pages Minimal theme with custom CSS enhancements. You can change the theme in `_config.yml` by updating the `remote_theme` value.

## Testing Locally (Optional)

To preview your site locally before deploying:

1. Install Jekyll:
   ```bash
   gem install bundler jekyll
   ```

2. Create a `Gemfile` with:
   ```ruby
   source 'https://rubygems.org'
   gem 'github-pages', group: :jekyll_plugins
   ```

3. Install dependencies:
   ```bash
   bundle install
   ```

4. Run the local server:
   ```bash
   bundle exec jekyll serve
   ```

5. Open `http://localhost:4000` in your browser

## SEO & Analytics

### Google Analytics (Optional)

1. Create a Google Analytics account
2. Get your tracking ID
3. Add it to `_config.yml` under `google_analytics:`

### Social Media Preview

When sharing your site on social media, the preview is controlled by `_config.yml`:
- `title`: Shows as the main heading
- `description`: Shows as the preview text
- `logo`: Profile image shown in preview

## Troubleshooting

**Images not showing?**
- Check file paths are correct
- Ensure images are in `assets/images/` directory
- Verify file names match exactly (case-sensitive)

**Site not updating?**
- GitHub Pages can take 5-10 minutes to rebuild
- Check the "Actions" tab in your repo for build status
- Clear your browser cache

**Styling looks different?**
- Ensure `assets/css/style.scss` is in the correct location
- Check that the file has the front matter (`---` at the top)

**Contact form not working?**
- Verify you've replaced `YOUR_FORM_ID` with your actual Formspree ID
- Test with Formspree dashboard
- Check spam folder for test emails

## Next Steps

1. ✅ Add your images (profile photo & logos)
2. ✅ Update all personal information in content files
3. ✅ Set up contact form (if desired)
4. ✅ Test locally or push to GitHub
5. ✅ Enable GitHub Pages in settings
6. ✅ Share your new portfolio site!

## Technologies Used

- **Jekyll**: Static site generator
- **GitHub Pages**: Free hosting
- **Minimal Theme**: Clean, professional theme
- **Custom CSS**: Modern styling enhancements
- **Markdown**: Easy content editing
- **Formspree**: Contact form backend (optional)

## Support

For issues with:
- **GitHub Pages**: [GitHub Pages Documentation](https://docs.github.com/pages)
- **Jekyll**: [Jekyll Documentation](https://jekyllrb.com/docs/)
- **This Site**: Open an issue in this repository

## License

This website is built for personal portfolio use. Feel free to use it as a template for your own portfolio!

---

Built with ❤️ using GitHub Pages and Jekyll