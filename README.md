# CG Jam Area Menu - Next.js

A sophisticated animated navigation menu built with Next.js 15 and GSAP animations. This project showcases advanced web animations and interactive menu experiences.

## 🚀 Features

### Core Functionality
- **Advanced Menu System**: Full-screen overlay menu with smooth reveal/hide animations
- **Interactive Navigation**: Mouse-following menu that responds to cursor movement
- **Text Animations**: Character-by-character text animations using GSAP SplitText
- **Dynamic Highlighting**: Adaptive link highlighter that matches text width
- **Responsive Design**: Mobile-optimized with touch-friendly interactions

### Technical Features
- **Next.js 15**: Latest React framework with App Router
- **React 19**: Latest React features and optimizations
- **GSAP Animations**: Professional-grade animations with React integration
- **Modern CSS**: Custom properties, mix-blend-mode, and advanced layouts
- **Performance Optimized**: Will-change properties and efficient DOM manipulation

## 🛠️ Tech Stack

- **Framework**: Next.js 15.5.0
- **React**: 19.1.0
- **Animation**: GSAP 3.13.0 + @gsap/react 2.1.2
- **Styling**: CSS with custom properties
- **Fonts**: Anton (headings), DM Sans (body)
- **Development**: ESLint 9

## 📁 Project Structure

```
cg-jamarea-menu-nextjs/
├── src/
│   ├── app/
│   │   ├── client-layout.js    # Client-side layout wrapper
│   │   ├── globals.css         # Global styles and variables
│   │   ├── layout.js           # Root layout component
│   │   └── page.js             # Home page component
│   └── Menu/
│       ├── Menu.jsx            # Main menu component
│       └── Menu.css            # Menu-specific styles
├── public/
│   ├── menu_img.jpg            # Menu background image
│   └── [other assets]
├── package.json
├── next.config.mjs
└── eslint.config.mjs
```

## 🎨 Design System

### Colors
- **Dark**: `#1e1e1e` (Background)
- **Light**: `#fefff8` (Text)
- **Accent**: `#fca311` (Highlights)

### Typography
- **Headings**: Anton (10rem desktop, 4rem mobile)
- **Body**: DM Sans (0.8rem)
- **Letter Spacing**: -0.1rem to -0.2rem

### Breakpoints
- **Desktop**: > 1000px (Full animations)
- **Mobile**: ≤ 1000px (Simplified interactions)

## 🚀 Getting Started

### Prerequisites
- Node.js 18.17 or later
- npm, yarn, pnpm, or bun

### Local Development

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd cg-jamarea-menu-nextjs
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or
   yarn install
   # or
   pnpm install
   # or
   bun install
   ```

3. **Run the development server**
   ```bash
   npm run dev
   # or
   yarn dev
   # or
   pnpm dev
   # or
   bun dev
   ```

4. **Open your browser**
   Navigate to [http://localhost:3000](http://localhost:3000)

### Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run start` - Start production server
- `npm run lint` - Run ESLint

## 🌐 Server Deployment

### Option 1: Vercel (Recommended)

1. **Connect to Vercel**
   ```bash
   npm install -g vercel
   vercel login
   ```

2. **Deploy**
   ```bash
   vercel
   ```

3. **Production deployment**
   ```bash
   vercel --prod
   ```

### Option 2: Traditional Server

1. **Build the application**
   ```bash
   npm run build
   ```

2. **Start production server**
   ```bash
   npm run start
   ```

3. **Environment setup**
   ```bash
   # Set Node environment
   export NODE_ENV=production
   
   # Set port (optional)
   export PORT=3000
   ```

### Option 3: Docker Deployment

1. **Create Dockerfile**
   ```dockerfile
   FROM node:18-alpine
   
   WORKDIR /app
   
   COPY package*.json ./
   RUN npm ci --only=production
   
   COPY . .
   RUN npm run build
   
   EXPOSE 3000
   
   CMD ["npm", "start"]
   ```

2. **Build and run**
   ```bash
   docker build -t cg-jamarea-menu .
   docker run -p 3000:3000 cg-jamarea-menu
   ```

### Option 4: PM2 Process Manager

1. **Install PM2**
   ```bash
   npm install -g pm2
   ```

2. **Create ecosystem file** (`ecosystem.config.js`)
   ```javascript
   module.exports = {
     apps: [{
       name: 'cg-jamarea-menu',
       script: 'npm',
       args: 'start',
       instances: 'max',
       exec_mode: 'cluster',
       env: {
         NODE_ENV: 'production',
         PORT: 3000
       }
     }]
   }
   ```

3. **Deploy with PM2**
   ```bash
   npm run build
   pm2 start ecosystem.config.js
   pm2 save
   pm2 startup
   ```

## 🔧 Configuration

### Environment Variables
Create a `.env.local` file for local development:
```env
NEXT_PUBLIC_SITE_URL=http://localhost:3000
```

### Next.js Configuration
The project uses the default Next.js configuration. Customize `next.config.mjs` if needed:
```javascript
/** @type {import('next').NextConfig} */
const nextConfig = {
  // Add custom configuration here
}

export default nextConfig
```

## 📱 Responsive Behavior

### Desktop (> 1000px)
- Full mouse-following animations
- Character-by-character text effects
- Dynamic link highlighting
- Background image display

### Mobile (≤ 1000px)
- Simplified touch interactions
- Vertical menu layout
- Hidden background image
- Optimized typography scaling

## 🎭 Animation Features

### Menu Interactions
- **Reveal Animation**: Clip-path based overlay reveal
- **Text Animations**: SplitText character animations
- **Mouse Following**: Lerp-based smooth cursor tracking
- **Link Highlighting**: Dynamic width and position adaptation

### Performance Optimizations
- `will-change` CSS properties for GPU acceleration
- Efficient DOM manipulation with refs
- Optimized animation loops
- Mobile-specific animation disabling

## 🐛 Troubleshooting

### Common Issues

1. **GSAP not working**
   ```bash
   npm install gsap @gsap/react
   ```

2. **Fonts not loading**
   - Check internet connection
   - Verify Google Fonts URL in `globals.css`

3. **Animations not smooth**
   - Ensure hardware acceleration is enabled
   - Check browser compatibility

4. **Build errors**
   ```bash
   rm -rf node_modules package-lock.json
   npm install
   npm run build
   ```

### Browser Support
- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

## 📄 License

This project is private and proprietary. All rights reserved.

## 🤝 Contributing

This is a private project. For questions or issues, please contact the development team.

## 📞 Support

For technical support or questions:
- Email: hello@codegrid.com
- Phone: +47 1234 567890

---

**Built with ❤️ by Codegrid**
