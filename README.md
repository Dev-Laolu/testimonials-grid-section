# Testimonials Grid Section

A fully responsive testimonials grid section showcasing verified graduate reviews. Built with clean HTML and CSS, featuring a modern design with smooth animations and a mobile-first approach.

![Project Preview](design/desktop-design.jpg)

## 🚀 Live Demo

Open `index.html` in your browser to view the project locally.

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Screenshots](#screenshots)
- [Installation](#installation)
- [Usage](#usage)
- [Responsive Design](#responsive-design)
- [Browser Support](#browser-support)
- [Author](#author)
- [License](#license)

## 🎯 Overview

This project displays a collection of testimonials in a responsive grid layout that adapts seamlessly across mobile, tablet, and desktop devices. Each testimonial card features user information, a highlighted quote, and detailed feedback from verified graduates.

## ✨ Features

- ✅ **Fully Responsive Design** - Optimized for mobile (375px), tablet (768px), and desktop (1440px+)
- ✅ **Modern CSS Grid Layout** - Utilizes CSS Grid for flexible, powerful layouts
- ✅ **Smooth Animations** - Hover effects with elevation and transitions
- ✅ **Semantic HTML5** - Accessible markup with proper structure
- ✅ **CSS Custom Properties** - Maintainable theming system with CSS variables
- ✅ **Premium Aesthetics** - Professional color scheme and typography
- ✅ **Accessibility Features** - Reduced motion support for users with motion sensitivity
- ✅ **Print-Friendly** - Optimized styles for printing

## 🛠️ Tech Stack

### Core Technologies
- **HTML5** - Semantic markup and structure
- **CSS3** - Styling and responsive design

### CSS Features Used
- **CSS Grid Layout** - Advanced grid positioning
- **CSS Flexbox** - Flexible box layouts
- **CSS Custom Properties (Variables)** - Dynamic theming
- **Media Queries** - Responsive breakpoints
- **CSS Transitions** - Smooth animations
- **Pseudo-elements** - Enhanced styling

### Typography
- **Google Fonts** - [Barlow Semi Condensed](https://fonts.google.com/specimen/Barlow+Semi+Condensed)
  - Weights: 500 (Medium), 600 (Semi-Bold)

### Design Methodology
- **Mobile-First Approach** - Progressive enhancement from mobile to desktop
- **BEM-like Naming** - Clear, maintainable CSS class names
- **Modular CSS** - Organized sections with clear separation of concerns

## 📸 Screenshots

### Desktop View (1440px)
![Desktop Design](design/desktop-design.jpg)

### Mobile View (375px)
![Mobile Design](design/mobile-design.jpg)

## 📦 Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/Dev-Laolu/testimonials-grid-section.git
   ```

2. **Navigate to the project directory**
   ```bash
   cd testimonials-grid-section
   ```

3. **Open in browser**
   ```bash
   open index.html
   ```
   
   Or simply double-click `index.html` in your file explorer.

## 🎮 Usage

### Local Development

**Option 1: Direct File Access**
- Simply open `index.html` in your preferred browser

**Option 2: Local Server (Recommended)**
```bash
# Using Python 3
python3 -m http.server 8000

# Using Node.js (if you have http-server installed)
npx http-server

# Using PHP
php -S localhost:8000
```

Then visit `http://localhost:8000` in your browser.

### File Structure
```
testimonials-grid-section/
├── index.html          # Main HTML file
├── styles.css          # CSS styles and responsive design
├── design/             # Design mockups
│   ├── desktop-design.jpg
│   └── mobile-design.jpg
└── README.md          # Project documentation
```

## 📱 Responsive Design

### Breakpoints

| Device | Breakpoint | Layout |
|--------|-----------|--------|
| Mobile | < 768px | Single column, stacked cards |
| Tablet | 768px - 1023px | 2-column grid |
| Desktop | ≥ 1024px | 4-column grid with custom spans |

### Desktop Grid Layout (1024px+)
- **Daniel Clifford** (Purple): 2 columns wide, row 1
- **Jonathan Walters** (Gray): 1 column, row 1
- **Jeanette Harmon** (White): 1 column, row 2
- **Patrick Abrams** (Dark): 2 columns wide, row 2
- **Kira Whittle** (White): 1 column, spans 2 rows

## 🌐 Browser Support

- ✅ Chrome (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Edge (latest)
- ✅ Opera (latest)

**Note:** This project uses modern CSS features (Grid, Custom Properties). IE11 is not supported.

## 👨‍💻 Author

**Dev-Laolu**

- GitHub: [@Dev-Laolu](https://github.com/Dev-Laolu)
- LinkedIn: [linkedin.com/in/olayinkahopewell](https://www.linkedin.com/in/olayinkahopewell/)
- Website: [dev-laolu.com]([https://sites.google.com/view/laoluthecreator/](https://sites.google.com/view/laoluthecreator/))

For more information about my work and other projects, feel free to connect!

## 📄 License

This project is open source under frontend mentor for learning purposes.

---

## 🙏 Acknowledgments

- Design inspiration from modern testimonial sections
- Google Fonts for typography
- Avatar placeholders from [Pravatar](https://pravatar.cc)

## 🔮 Future Enhancements

- [ ] Add dark mode toggle
- [ ] Implement scroll animations
- [ ] Add more testimonial cards
- [ ] Create testimonial submission form
- [ ] Add filtering by category
- [ ] Implement carousel view for mobile

---

**Made with ❤️ by Dev-Laolu**
