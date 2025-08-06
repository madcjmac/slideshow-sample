# Base44 Showcase Studio

A modern, interactive slideshow application built with Next.js, Tailwind CSS, and Framer Motion, featuring glassmorphism design and advanced animations.

## Features

- 🎨 **Glassmorphism Design** - Beautiful translucent glass-like UI elements
- ⚡ **Smooth Animations** - Powered by Framer Motion for seamless transitions
- 📱 **Mobile-First** - Responsive design that works on all devices
- 🎭 **Interactive Slideshows** - Engaging presentations with progress tracking
- 📤 **File Upload** - Drag-and-drop file upload functionality
- 🎯 **SPA Navigation** - Single-page application experience
- 🔧 **Modern Stack** - Built with Next.js 14 and React 18

## Getting Started

### Prerequisites

- Node.js 16+ 
- npm or yarn

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd base44-showcase-studio
```

2. Install dependencies:
```bash
npm install
# or
yarn install
```

3. Run the development server:
```bash
npm run dev
# or
yarn dev
```

4. Open [http://localhost:3000](http://localhost:3000) in your browser.

## Project Structure

```
├── components/          # React components
│   ├── ui/             # Reusable UI components
│   ├── Layout.js       # Main layout wrapper
│   └── LoadingSkeleton.js
├── pages/              # Next.js pages
│   ├── index.js        # Home page
│   ├── slideshow.js    # Slideshow demo
│   ├── gallery.js      # Gallery page
│   └── _app.js         # App wrapper
├── styles/             # Styling
│   └── globals.css     # Global styles and Tailwind
├── hooks/              # Custom React hooks
├── lib/                # Utility functions
├── data/               # Static data and content
└── public/             # Static assets
```

## Key Features

### Glassmorphism Design
- Translucent backgrounds with backdrop blur
- Subtle borders and shadows
- Support for light and dark modes
- Consistent glass styling across components

### Interactive Slideshows
- Auto-play functionality with progress tracking
- Keyboard navigation support
- Smooth transitions and animations
- Multiple animation types (fade, slide, scale)

### File Upload
- Drag-and-drop interface
- Multiple file type support
- File validation and preview
- Local storage integration

### Mobile Experience
- Bottom navigation bar for mobile
- Touch-friendly interactions
- Responsive breakpoints
- Optimized animations for mobile

## Technologies Used

- **Next.js 14** - React framework with SSR
- **React 18** - Component library
- **Tailwind CSS** - Utility-first CSS framework
- **Framer Motion** - Animation library
- **Radix UI** - Accessible component primitives
- **Lucide React** - Icon library

## Customization

### Colors
The app uses Base44's color scheme defined in `tailwind.config.js`:
- Primary: Indigo (#6366f1)
- Secondary: Purple (#8b5cf6) 
- Accent: Cyan (#06b6d4)

### Animations
Custom animations are defined in the Tailwind config and can be modified in:
- `tailwind.config.js` - Animation keyframes
- `data/slideshows.js` - Slide animation variants

### Content
Slideshow content can be customized in:
- `data/slideshows.js` - Demo slideshow data
- `pages/slideshow.js` - Slideshow component

## Performance

- Optimized bundle size with tree shaking
- Lazy loading of components
- Image optimization with Next.js
- CSS purging in production
- Minimal JavaScript runtime

## Browser Support

- Chrome 88+
- Firefox 78+
- Safari 14+
- Edge 88+

## License

MIT License - see LICENSE file for details.

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

---

**Made using PantheraBuilder**