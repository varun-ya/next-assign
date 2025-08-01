# NextJS Responsive App with Routing, Navbar, and Theme Toggle

A responsive Next.js application featuring file-based routing, responsive navigation with dropdown menus, and a global dark/light theme toggle.

## Features Implemented

### ✅ Core Requirements
- **Next.js Setup**: Complete Next.js project with proper file structure
- **Responsive Navigation Bar**: 
  - Responsive navbar with hamburger menu for mobile
  - Menu items: Home, About, Services, Contact
  - Dropdown submenu under Services (Web Development, SEO, Consulting)
  - Dynamic routing under Web Development (MERN, MEAN, .NET)
- **File-based Routing**: All pages use Next.js pages directory routing
- **Dark/Light Theme Toggle**: 
  - Global theme toggle button in navbar
  - Theme persisted in localStorage
  - Smooth transitions between themes
- **Plain CSS Styling**: No Tailwind or CSS-in-JS, organized in separate CSS files

### ✅ Bonus Features
- **Transition Effects**: Smooth transitions between themes and hover states
- **Active Page Indicator**: Current page highlighted in navbar
- **Responsive Design**: Mobile-first approach with hamburger menu
- **Theme Persistence**: Theme choice saved and restored on page refresh

## Project Structure

```
nextjs/
├── components/
│   └── Navbar.js              # Responsive navigation component
├── pages/
│   ├── _app.js                # Main app with theme management
│   ├── index.js               # Home page
│   ├── about.js               # About page
│   ├── contact.js             # Contact page
│   └── services/
│       ├── seo.js             # SEO services page
│       ├── consulting.js      # Consulting services page
│       └── web-development/
│           ├── mern.js        # MERN stack page
│           ├── mean.js        # MEAN stack page
│           └── dotnet.js      # .NET development page
├── styles/
│   ├── globals.css            # Global styles
│   ├── navbar.css             # Navigation styles
│   └── theme.css              # Theme variables and transitions
├── package.json
├── next.config.js
└── README.md
```

## How to Run the Project

1. **Install Dependencies**:
   ```bash
   npm install
   ```

2. **Run Development Server**:
   ```bash
   npm run dev
   ```

3. **Open in Browser**:
   Navigate to [http://localhost:3000](http://localhost:3000)

4. **Build for Production**:
   ```bash
   npm run build
   npm start
   ```

## Navigation Structure

- **Home** (`/`) - Landing page with feature overview
- **About** (`/about`) - About page with mission and technologies
- **Services** (dropdown)
  - **Web Development** (sub-dropdown)
    - **MERN** (`/services/web-development/mern`) - MERN stack info
    - **MEAN** (`/services/web-development/mean`) - MEAN stack info
    - **.NET** (`/services/web-development/dotnet`) - .NET development info
  - **SEO** (`/services/seo`) - SEO services
  - **Consulting** (`/services/consulting`) - Consulting services
- **Contact** (`/contact`) - Contact information and form

## Theme Toggle

- Click the theme toggle button (🌙/☀️) in the navbar
- Theme preference is automatically saved to localStorage
- Smooth transitions between light and dark modes
- All pages and components respect the selected theme

## Responsive Design

- **Desktop**: Full navigation with dropdown menus
- **Mobile/Tablet**: Hamburger menu with collapsible navigation
- **Breakpoint**: 768px for mobile responsiveness

## Technologies Used

- **Next.js 14** - React framework with file-based routing
- **React 18** - Frontend library
- **CSS3** - Plain CSS with CSS variables for theming
- **JavaScript ES6+** - Modern JavaScript features

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Extra Work Done

1. **Enhanced UX**: Smooth transitions and hover effects
2. **Accessibility**: Proper semantic HTML and keyboard navigation
3. **Performance**: Optimized CSS with CSS variables
4. **Mobile-First**: Responsive design starting from mobile
5. **Theme Persistence**: localStorage integration for theme preference
6. **Active States**: Visual feedback for current page and hover states