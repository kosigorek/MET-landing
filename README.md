# The MET Landing Page

A responsive landing page for The Metropolitan Museum of Art in New York, created to present the museum's opening hours, exhibitions, online resources and contact details.

## Project Description

The MET Landing Page is a single-page website that helps visitors plan a trip to the museum. It includes the opening hours of The Met Fifth Avenue and The Met Cloisters, featured exhibitions, online resources, and a contact section with phone numbers, addresses and a form. The layout follows a Figma design and adapts to mobile, tablet and desktop screens.

This is a non-commercial portfolio project and is not affiliated with the museum.

## Technical Requirements

To run this project, you will need:

- **[Node.js](https://nodejs.org/)** (version 20.x or newer): runs the development server and build tools.
- **npm** (included with Node.js): installs the project dependencies.
- **[Git](https://git-scm.com/)**: clones the repository.

## Installation and Setup

To install the project and run it locally, follow these steps:

1. **Clone the repository:**

   ```bash
   git clone https://github.com/kosigorek/MET-landing.git
   ```

2. **Navigate to the project directory:**

   ```bash
   cd MET-landing
   ```

3. **Install dependencies:**

   ```bash
   npm install
   ```

4. **Start the local development server:**

   ```bash
   npm start
   ```

## Usage

After starting the project, open [http://localhost:8080](http://localhost:8080) in your browser. When you change files in the `src` folder, the page updates automatically.

To create a production build, run:

```bash
npm run build
```

The compiled files are saved to the `dist` folder.

## Features

- **Responsive Design:** separate layouts for mobile, tablet (from 744px) and desktop (from 1024px).
- **Full-Screen Menu:** opens and closes with pure CSS (`:target`), without JavaScript.
- **Smooth Navigation:** menu links scroll smoothly to the page sections.
- **Quick Contacts:** phone numbers are clickable, and addresses open in Google Maps.
- **Contact Form:** uses built-in browser validation. This is a demo form, so messages are not sent.
- **Interactive Elements:** hover effects on links, buttons, icons and images.
- **Accessibility:** semantic HTML, text alternatives for images and labels for icon links.

## Example

- **Live demo:** [DEMO LINK](https://kosigorek.github.io/MET-landing/)
- **Design reference:** [THE MET in Figma](https://www.figma.com/design/lSR1m42L9YwzQwzzxKwHpw/THE-MET?node-id=8590-627)

## Technologies Used

This project was built using the following technologies:

- **HTML5:** semantic page structure.
- **CSS3:** layout with Grid and Flexbox, media queries, transitions.
- **Sass (SCSS):** variables, mixins and a separate file for each block.
- **BEM:** class naming methodology.
- **Google Fonts:** Cinzel and Roboto.
- **Parcel:** development server and production build.
- **npm:** dependency and script management.
- **Git and GitHub:** version control and repository hosting.
- **GitHub Pages:** hosting for the live demo.

## Contribution Guidelines

If you wish to contribute to this project, please follow these steps:

1. **Fork the repository:** create your own copy of the project on GitHub.
2. **Clone your fork:** download your copy to your local machine.
3. **Create a branch:** develop your feature or fix on a separate branch.
4. **Submit a pull request:** propose your changes to be merged into the main project.

## License

This project is licensed under the GNU General Public License v3.0. See the [LICENSE](LICENSE) file for details.
