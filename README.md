# Shivam Arts - Premium Art Portfolio Website

A modern, responsive portfolio website for selling premium hand-drawn sketches, portraits, and paintings.

## 🚀 Quick Start

### Prerequisites
- Node.js 16.x or higher
- npm or yarn

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/shivammunot1908-collab/Sketches-and-painting-.git
cd Sketches-and-painting-
```

2. **Install dependencies**
```bash
npm install
```

3. **Run the development server**
```bash
npm run dev
```

4. **Open in browser**
Navigate to `http://localhost:3000`

## 📦 Build & Deployment

### Production Build
```bash
npm run build
npm start
```

### Deploy to Vercel
The easiest way to deploy is using [Vercel](https://vercel.com):

1. Push your code to GitHub
2. Connect your GitHub repo to Vercel
3. Click "Deploy"
4. Your site will be live!

## 📁 Project Structure

```
├── src/
│   └── app/
│       ├── globals.css          # Global styles with Tailwind
│       ├── layout.tsx           # Root layout with metadata
│       └── page.tsx             # Main portfolio page
├── public/                       # Static assets
├── tailwind.config.js           # Tailwind CSS configuration
├── postcss.config.js            # PostCSS configuration
├── next.config.js               # Next.js configuration
├── tsconfig.json                # TypeScript configuration
└── package.json                 # Dependencies
```

## 🎨 Features

- ✨ Modern dark theme with gold accents
- 📱 Fully responsive design (mobile, tablet, desktop)
- 🖼️ Featured gallery section with artworks
- 👤 About the artist section with stats
- 💬 Client testimonials
- 🎯 Custom order call-to-action
- 🔗 Social media links
- ⚡ Smooth animations and hover effects
- 🚀 Optimized performance with Next.js
- 📊 SEO friendly with metadata

## 🔧 Customization

### Update Artwork
Edit the `artworks` array in `src/app/page.tsx`:

```typescript
const artworks = [
  {
    title: "Your Artwork Title",
    type: "Art Type",
    price: "₹Price",
    image: "Image URL",
  },
  // Add more artworks...
];
```

### Change Colors
Modify the Tailwind classes throughout the component. Current color scheme:
- Primary: Gold (`text-yellow-400`)
- Background: Black (`bg-black`)
- Accents: Zinc shades (`bg-zinc-900`, `bg-zinc-950`)

### Update Social Links
Replace the `#` with your actual social media URLs in the footer section.

## 📧 Contact Links

Update the button links to connect to your:
- Email: `mailto:your-email@example.com`
- WhatsApp: `https://wa.me/your-number`
- Instagram: `https://instagram.com/your-username`

## 🌐 Environment Variables (Optional)

Create a `.env.local` file if you need to add environment variables:

```
NEXT_PUBLIC_SITE_URL=http://localhost:3000
```

## 📝 SEO

The website includes:
- Meta title and description
- Open Graph tags for social sharing
- Semantic HTML structure
- Mobile viewport configuration

To further improve SEO:
1. Add schema.json markup for rich snippets
2. Create a sitemap.xml
3. Add robots.txt
4. Optimize images with Next.js Image component

## 🚀 Performance Optimization

This site is already optimized with:
- Next.js server-side rendering
- CSS minification via Tailwind
- Image optimization settings
- Mobile-first responsive design

## 🎯 Next Steps

1. ✅ Replace placeholder images with your artwork
2. ✅ Update artist name, prices, and descriptions
3. ✅ Add your social media links
4. ✅ Connect payment gateway (Razorpay, Stripe, etc.)
5. ✅ Add contact form functionality
6. ✅ Deploy to Vercel or hosting platform

## 🐛 Troubleshooting

### Port already in use
```bash
npm run dev -- -p 3001
```

### Clear cache and reinstall
```bash
rm -rf node_modules .next
npm install
npm run dev
```

## 📄 License

This project is open source and available under the MIT License.

## 💬 Support

For questions or issues, please create an issue on GitHub.

---

**Made with ❤️ for Shivam Arts**
