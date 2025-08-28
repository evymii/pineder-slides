# 🚀 Pineder Slide Deck

A **futuristic, animated slide deck** showcasing the Pineder mentorship platform. Built with Next.js, React, TypeScript, Tailwind CSS, and Framer Motion.

## ✨ Features

- **14 Interactive Slides** covering all aspects of the Pineder project
- **3D Animations** with Framer Motion and Three.js
- **Responsive Design** for both desktop and mobile
- **Light Theme** with futuristic gradients and glassmorphism effects
- **Easy Customization** - modify content without touching code
- **Auto-play Mode** with 5-second intervals
- **Keyboard Navigation** (arrow keys, spacebar)
- **Touch Support** for mobile devices

## 🎯 Slide Content

1. **Introduction** - Welcome to Pineder
2. **Team Introduction** - Meet the development team
3. **Project Goals** - What we set out to achieve
4. **The Challenge** - Problems identified and solved
5. **Design Philosophy** - Core design principles
6. **Web Landing Page** - Desktop experience preview
7. **Mobile Experience** - Responsive design showcase
8. **User Journey** - Step-by-step user experience
9. **QR Code Access** - Quick platform access
10. **Before & After** - Transformation showcase
11. **User Feedback** - What teachers and classmates said
12. **Future Vision** - What we'd build with more time
13. **Real-World Impact** - Making Pineder production-ready
14. **Thank You** - Questions & discussion

## 🛠️ Tech Stack

- **Frontend**: Next.js 14, React 18, TypeScript 5
- **Styling**: Tailwind CSS 3, Custom CSS animations
- **Animations**: Framer Motion, CSS keyframes
- **3D Effects**: Three.js, React Three Fiber
- **Icons**: Lucide React
- **Build Tool**: Next.js built-in bundler

## 🚀 Quick Start

### 1. Install Dependencies

```bash
npm install
# or
yarn install
```

### 2. Run Development Server

```bash
npm run dev
# or
yarn dev
```

### 3. Open Browser

Navigate to [http://localhost:3000](http://localhost:3000)

## 🎨 Customization Guide

### Easy Content Changes

All slide content is stored in `src/utils/slideData.ts`. You can modify:

- **Team Members**: Update names, roles, and contributions
- **Project Goals**: Change objectives and metrics
- **Problems Solved**: Modify challenges and solutions
- **User Feedback**: Update testimonials and ratings
- **Future Features**: Adjust roadmap and priorities

### Example: Update Team Members

```typescript
// src/utils/slideData.ts
export const teamMembers: TeamMember[] = [
  {
    name: "Your Name",
    role: "Full-Stack Developer",
    contribution: "Theme System, Frontend Architecture, UI/UX Design",
  },
  // Add more team members...
];
```

### Example: Update Project Goals

```typescript
export const projectGoals: ProjectGoal[] = [
  {
    title: "Your Goal Title",
    description: "Your goal description",
    metrics: ["Metric 1", "Metric 2", "Metric 3"],
    timeline: "Your timeline",
  },
];
```

### Colors and Themes

The slide deck uses a consistent color scheme defined in `tailwind.config.js`:

- **Primary**: Blue tones (`#0ea5e9`)
- **Accent**: Green tones (`#22c55e`)
- **Dark**: Gray tones for text and backgrounds

### Adding New Slides

1. **Create Slide Component** in `src/components/slides/`
2. **Add to slideData.ts** with unique content identifier
3. **Update SlideDeck.tsx** to render the new slide
4. **Import in SlideDeck.tsx**

## 🎮 Controls

### Navigation

- **Arrow Keys**: Navigate between slides
- **Spacebar**: Play/Pause auto-play
- **Click**: Navigate to specific slide
- **Home Button**: Return to first slide

### Auto-play

- **Play Button**: Start automatic slide progression
- **Pause Button**: Stop auto-play
- **5-second intervals** between slides

## 📱 Responsive Design

The slide deck automatically adapts to:

- **Desktop**: Full-screen presentation mode
- **Tablet**: Optimized layout for medium screens
- **Mobile**: Touch-friendly navigation and layout

## 🎬 Animation Features

- **Entrance Animations**: Slides fade in with smooth transitions
- **Hover Effects**: Interactive elements respond to user input
- **3D Transforms**: Cards rotate and scale on hover
- **Staggered Animations**: Elements animate in sequence
- **Floating Elements**: Background elements with continuous motion

## 🔧 Development

### Project Structure

```
src/
├── components/
│   ├── SlideDeck.tsx          # Main slide controller
│   └── slides/                # Individual slide components
├── utils/
│   └── slideData.ts           # All slide content and data
├── types/
│   └── slides.ts              # TypeScript interfaces
├── styles/
│   └── globals.css            # Global styles and animations
└── pages/
    └── index.tsx              # Main page
```

### Adding Images/Videos

1. **Place media** in `public/` directory
2. **Update slideData.ts** with image paths
3. **Import in slide components** as needed

### Custom Animations

Add new animations in `tailwind.config.js`:

```javascript
animation: {
  'your-animation': 'yourAnimation 2s ease-in-out infinite',
},
keyframes: {
  yourAnimation: {
    '0%, 100%': { transform: 'scale(1)' },
    '50%': { transform: 'scale(1.1)' },
  },
}
```

## 🚀 Deployment

### Build for Production

```bash
npm run build
npm start
```

### Deploy to Vercel

```bash
npm install -g vercel
vercel
```

### Deploy to Netlify

```bash
npm run build
# Upload dist/ folder to Netlify
```

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📞 Support

For questions or support:

- **Email**: team@pineder.com
- **GitHub**: github.com/pineder
- **LinkedIn**: linkedin.com/company/pineder

---

**Built with ❤️ by the Pineder Team**

_Revolutionizing mentorship through technology_
# pineder-slides
