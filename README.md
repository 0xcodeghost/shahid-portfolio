# Muhammad Shahid | Developer Portfolio

A responsive, modern developer portfolio showcasing my technical skills, academic background, projects, and contact information. Built using HTML, CSS, and JavaScript with a professional dark navy design and an optional light theme.

**Live Demo:** https://shahid-portfolio-rose.vercel.app/
| Dark theme | Light theme |
|---|---|
| ![Dark theme](screenshots/portfolio-dark.png) | ![Light theme](screenshots/portfolio-light.png) |

## Features

- Responsive design for desktop, tablet, and mobile devices.
- Professional dark navy theme with blue accents.
- Dark / light theme toggle that remembers the visitor's choice (localStorage).
- Sticky navigation bar with smooth scrolling.
- Mobile-friendly hamburger navigation menu.
- Hero section introducing me as a Junior Web Developer.
- About section highlighting my background and development journey.
- Technical skills organized into categories.
- Project cards with "View Details" popups (modals) showing key features and technologies.
- Education section displaying my academic qualifications.
- Downloadable CV in PDF format.
- Contact section with clickable email and phone links.
- GitHub and LinkedIn profile links.
- Footer with automatically updated copyright year.
- Custom "MS" logo badge, hover effects, and smooth CSS transitions.

## Tech Stack

HTML5, CSS3, JavaScript (ES6+), CSS Flexbox, CSS Grid, CSS Media Queries, CSS Variables, DOM Manipulation, localStorage API, Git, GitHub, VS Code, and Vercel.

## Featured Projects

### 1. Khilji Brothers Engineering Co. — Contractor Website

A full-stack contractor company website featuring a dynamic project portfolio, category filtering, an admin panel, and contact message management.

**Technologies:** Node.js, Express.js, EJS, MongoDB Atlas, Cloudinary, CSS3.

**GitHub:** https://github.com/0xcodeghost/contractor-site-updated

### 2. Online Food Ordering System — Final Year Project

A food ordering web application developed using Laravel, Vue.js 3, and MySQL, including restaurant management and onboarding features.

**Technologies:** Laravel, Vue.js 3, MySQL, Vue Router, Vuex, Laravel Sanctum, Tailwind CSS, Bootstrap, and Vite.

**GitHub:** https://github.com/0xcodeghost/online-food-ordering-systemm

## How It Works

- **Navigation:** JavaScript toggles the mobile navigation menu using CSS classes. Navigation links smoothly scroll to their respective sections.
- **Theme toggle:** All colors are CSS variables. Clicking the toggle changes a `data-theme` attribute on the page, which switches every color at once. The choice is saved in localStorage.
- **Project popups:** Project details are stored in a JavaScript object. One modal is filled with the selected project's data when "View Details" is clicked. It closes with the X button, a click outside the box, or the Escape key.
- **Responsive Design:** CSS Flexbox, Grid, and media queries adjust the layout for different screen sizes.
- **CV Download:** Visitors can download my CV directly from the portfolio.
- **Contact:** Email and phone links allow visitors to contact me directly.
- **Copyright Year:** JavaScript automatically displays the current year in the footer.

## Run Locally

1. Clone the repository:

   ```bash
   git clone https://github.com/0xcodeghost/shahid-portfolio.git
   ```

2. Open the project folder in VS Code.

3. Open `index.html` using VS Code Live Server.

Alternatively, open `index.html` directly in your browser.

## Project Structure

```text
shahid-portfolio/
│
├── index.html
├── README.md
├── .gitignore
│
├── src/
│   ├── css/
│   │   └── style.css
│   │
│   ├── js/
│   │   └── script.js
│   │
│   └── assets/
│       └── Shahid-CV.pdf
```

## What I Learned

- Building a complete responsive portfolio using HTML, CSS, and JavaScript.
- Creating layouts with CSS Flexbox and Grid.
- Using CSS variables for consistent colors and styling.
- Building a dark / light theme and saving the user's preference with localStorage.
- Creating modal popups with JavaScript, including keyboard and accessibility support.
- Implementing responsive navigation with JavaScript.
- Working with DOM manipulation and event listeners.
- Creating reusable and organized CSS styles.
- Using Git and GitHub for version control.
- Deploying a website using Vercel.

## Author

**Muhammad Shahid**  
Junior Web Developer  
Timergara, Lower Dir, Khyber Pakhtunkhwa, Pakistan

- **GitHub:** https://github.com/0xcodeghost
- **LinkedIn:** https://linkedin.com/in/shahid-khan-828a78338/
- **Email:** sakh82309@gmail.com

---

Built as **Task 1 — Developer Portfolio Website** of the Datheon Full Stack Web Development Internship.