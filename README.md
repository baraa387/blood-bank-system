# Blood Bank Management System

A full-stack web application for managing blood donations, connecting donors with patients in need, and streamlining hospital blood bank operations. Built as a **B.Sc. thesis project** in Information Systems.

> B.Sc. Information Systems – Misr University for Science and Technology (MUST), Egypt

---

## Features

- **Landing Page** – Responsive homepage with hero slider, about section, features overview, gallery, FAQ, and contact form
- **Blood Donation Form** – Donors can register with name, blood type, city, and preferred donation date
- **Blood Request Form** – Patients or hospitals can submit urgent blood requests
- **Admin Dashboard** – Manage donors, volunteers, needers, and messages through a sidebar-navigated panel
- **Admin Login** – Secured access to the admin dashboard
- **ERD & Database Design** – Fully designed relational database schema (MySQL)

---

## Screenshots

### Homepage
![Home](screenshots/01_home.png)

### About Section
![About](screenshots/03_about.png)

### Features
![Features](screenshots/04_features.png)

### Departments
![Departments](screenshots/05_departments.png)

### Blood Donation Form
![Donation Form](screenshots/07_blood_donation_form.png)

### Contact Section
![Contact](screenshots/08_contact.png)

### FAQ
![FAQ](screenshots/09_faq.png)

---

## Database Design (ERD)

The system is backed by a relational database with the following entities: Admin, Donators, Needers, Volunteers, Messages, and Hospitals.

![ERD](docs/erd.png)

---

## Project Structure

```
blood-bank-system/
├── index.html              # Main landing page
├── need-blood.html         # Blood request form
├── admin-login.html        # Admin authentication page
├── admin-dashboard.html    # Admin management panel
├── css/
│   ├── main.css            # Main site styles
│   ├── adminlogin.css      # Admin login styles
│   ├── adminpage.css       # Admin dashboard styles
│   ├── needers.css         # Blood request page styles
│   ├── bootstrap.min.css   # Bootstrap 5
│   └── fontawesome-free/   # Font Awesome icons
├── js/
│   ├── main.js             # Site navigation & UI logic
│   ├── bootstrap.bundle.min.js
│   ├── glightbox.min.js    # Lightbox for gallery
│   └── swiper-bundle.min.js # Image slider
├── images/                 # Logo, slides, gallery photos
├── screenshots/            # Application screenshots
└── docs/
    ├── erd.png             # Entity-Relationship Diagram
    └── erd.drawio          # Editable ERD source file
```

---

## Technologies

| Layer | Technology |
|-------|-----------|
| Frontend | HTML5, CSS3, JavaScript |
| UI Framework | Bootstrap 5, Font Awesome |
| Libraries | Swiper.js (slider), GLightbox (gallery), jQuery |
| Database Design | MySQL (ERD designed with draw.io) |
| Backend | PHP (server-side logic & API) |

---

## Getting Started

```bash
# Clone the repo
git clone https://github.com/baraa387/blood-bank-system.git
cd blood-bank-system

# Open in browser
# Simply open index.html in your browser — no server required for the frontend
```

---

## Key Concepts Demonstrated

| Concept | Implementation |
|---|---|
| Responsive web design | Bootstrap grid, mobile-first layout |
| UI/UX design | Hero slider, smooth scrolling, lightbox gallery |
| Database design | Normalised ERD with 6 entities and relationships |
| Admin panel | jQuery-based tabbed dashboard for CRUD operations |
| Form handling | Donation registration, blood requests, contact forms |

---

## Author

**Baraa Othman** – B.Sc. Information Systems, MUST, Egypt

---

## License

Educational project. Images used for demonstration purposes only.
