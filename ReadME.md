# Shubham Kumar Gope — Portfolio

A responsive personal portfolio website for **Shubham Kumar Gope**, a Java and full-stack software developer. The site presents his profile, technical toolkit, featured projects, and contact information in a clean dark-themed interface.

## Live Site

The portfolio is designed for GitHub Pages and can be hosted from this repository.

## Highlights

- Responsive layout for mobile, tablet, and desktop screens
- Dark and light theme toggle with saved preference
- Mobile navigation menu
- About section with developer profile and quick stats
- Technical toolkit grouped by backend, frontend, and database/tools
- Featured project cards with detailed architecture modals
- Contact section with GitHub, LinkedIn, email, and validated contact form UI
- Smooth scrolling, reveal animations, and accessible modal controls

## Featured Projects

### Flight Ticket Booking System

A full-stack Java web application for flight reservation, seat availability search, transactional booking, overbooking prevention, and PNR receipt generation.

**Stack:** Java, Servlets, JSP, JDBC, MySQL, Apache Tomcat 10

### EasySearch(ESearch) E-Commerce Platform

A responsive online store with product filtering, a persistent shopping cart, order history, checkout validation, and an admin dashboard for inventory management.

**Stack:** Spring Boot, React, MySQL, Docker,HTML,CSS

### TaskFlow Management API

A RESTful team task and sprint tracking API with project boards, status workflows, due-date reminders, Swagger documentation, validation, pagination, and exception handling.

**Stack:** Java, Spring Boot, Maven, Git, Docker

## Tech Stack

- **Markup:** HTML5
- **Styling:** CSS3, Tailwind CSS CDN
- **Interactivity:** Vanilla JavaScript
- **Backend experience:** Java, JSP, Servlets, JDBC
- **Database:** MySQL
- **Tools:** Maven, Apache Tomcat, Git, Docker
- **Deployment:** GitHub Pages

## Project Structure

```text
guts.github.io-portfolio/
├── index.html    # Portfolio layout, styling configuration, project data, and interactions
└── README.md     # Project documentation
```

## Run Locally

No build step or package installation is required.

1. Clone the repository:

   ```bash
   git clone https://github.com/thesurvivorGUTS361/guts.github.io-portfolio.git
   ```

2. Open the project folder:

   ```bash
   cd guts.github.io-portfolio
   ```

3. Open `index.html` directly in a browser, or run a local static server:

   ```bash
   python -m http.server 8000
   ```

4. Visit `http://localhost:8000` if using the local server.

## Deployment

This repository is suitable for GitHub Pages:

1. Push the repository to GitHub.
2. Open **Settings → Pages**.
3. Select the branch containing `index.html` as the source.
4. Save the settings and use the generated GitHub Pages URL.

## Contact

- **GitHub:** [thesurvivorGUTS361](https://github.com/thesurvivorGUTS361)
- **LinkedIn:** [Shubham Kumar Gope](https://www.linkedin.com/in/shubham-kumar-gope-144803243/)
- **Email:** [shubhamily.3000@gmail.com](mailto:shubhamily.3000@gmail.com)

## Notes

- The contact form currently provides client-side validation and a success feedback toast. It does not send messages to a backend service.
- The project cards link to the portfolio owner's GitHub profile because individual project repository URLs are not configured in the current site.
- Tailwind CSS is loaded through its CDN, so an internet connection is required for the CDN stylesheet to load.
- Also if you are reading this ,Thank You for Visiting my Github.I am eager learner with lots of curiosity.Once Again THANK YOU!!
