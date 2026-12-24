# The MET Landing Page

A responsive landing page for The Metropolitan Museum of Art in New York. It helps visitors plan a trip: check the opening hours of both museum locations, see featured exhibitions, explore online resources and find contact details.

This is a non-commercial portfolio project and is not affiliated with the museum.

## Live Preview

[View the live demo](https://kosigorek.github.io/MET-landing/)

## Design Reference

[THE MET design in Figma](https://www.figma.com/design/lSR1m42L9YwzQwzzxKwHpw/THE-MET?node-id=8590-627)

## Features

- Responsive layout for mobile, tablet (from 744px) and desktop (from 1024px)
- Full-screen navigation menu built with pure CSS (`:target`), without JavaScript
- Smooth scrolling to page sections
- Phone numbers that appear when hovering over the phone icon on desktop
- Clickable phone numbers and addresses that open in Google Maps
- Contact form with built-in browser validation (demo only: messages are not sent)
- Hover effects on links, buttons, icons and images

## Technologies Used

- **HTML5**: semantic markup
- **SCSS (Sass)**: variables, mixins and a separate file for each block
- **CSS Grid and Flexbox**: page layout
- **BEM**: class naming
- **Parcel**: development server and production build
- **Google Fonts**: Cinzel and Roboto

## Getting Started

### Prerequisites

- [Git](https://git-scm.com/)
- [Node.js](https://nodejs.org/) 20 or later (includes npm)

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/kosigorek/MET-landing.git
   ```

2. Go to the project folder:

   ```bash
   cd MET-landing
   ```

3. Install the dependencies:

   ```bash
   npm install
   ```

4. Start the development server:

   ```bash
   npm start
   ```

5. Open [http://localhost:8080](http://localhost:8080) in your browser.

### Production Build

```bash
npm run build
```

The compiled files are saved to the `dist` folder.

## Project Structure

```text
src/
├── images/        # Photos, logos and icons
├── scripts/       # JavaScript entry file
├── styles/
│   ├── blocks/    # Styles for each page block
│   ├── utils/     # Variables and mixins
│   └── style.scss # Main stylesheet
└── index.html
```

## Author

Ihor Kosiuk: [GitHub](https://github.com/kosigorek)
