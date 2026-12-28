# CUET School & College Website

A full-stack web application built for **Chittagong Engineering University School and College (CUET School & College)**, located on the campus of Chittagong University of Engineering and Technology (CUET).

The project combines a multi-page responsive frontend with a **PHP backend** connected to a local relational database via **XAMPP**.

> **Note:** Source code and database files are kept private. This repository serves as a showcase documenting the system architecture, features, and technology stack.

---

## Overview

Developed as a personal web development project (2023), this application pairs informational school pages with server-side backend connectivity on a local Apache/PHP/SQL stack:

- **Frontend:** Responsive homepage and linked informational pages covering the institution's background—School Branch (1973), College Branch (2000), and Junior Section English Version (2010)—along with navigation across core school sections.
- **Backend & Database:** Server-side PHP scripts connected to a local MySQL/MariaDB database configured and run through **XAMPP**.

---

## System Architecture

```mermaid
flowchart LR
    A["Frontend<br/>HTML5 / CSS3 / Bootstrap 4"] -->|"HTTP Requests & Sign In"| B["Backend<br/>PHP on Apache (XAMPP)"]
    B <-->|"Database Connection & Queries"| C[("Database<br/>MySQL / MariaDB (XAMPP)")]
```

- **Frontend Layer:** `home.html` with linked informational pages (`about.html`, `admission.html`, and administration page), custom stylesheet (`style.css`), and campus image assets.
- **Backend & Data Layer:** PHP files (`database.php` for database connectivity, `sign.php` for the sign-in route, and `index.php`) running locally with a XAMPP-managed SQL database.

---

## Key Features

- **Multi-Page Navigation:** Top menu structured around **Home**, **Admission**, **Administration**, **Students**, **Others**, and **Sign In**
- **Homepage Layout:** Full-width campus hero banner with an overlay **About** card, welcome section featuring campus assembly and faculty photos alongside brief institutional history, and footer
- **Backend Integration:** PHP-based server-side handling integrated with a local database via XAMPP
- **Database Connectivity:** Dedicated connection script (`database.php`) bridging the application scripts with stored database records
- **Responsive & Bilingual Styling:** Viewport-configured Bootstrap 4 layout with Google Fonts (`Poppins` for English, `Anek Bangla` for Bengali text)

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | HTML5, CSS3, Bootstrap 4.3.1 (CDN), Google Fonts (`Poppins`, `Anek Bangla`) |
| **Backend** | PHP |
| **Database** | MySQL / MariaDB (managed via XAMPP) |
| **Local Server** | Apache HTTP Server (XAMPP stack) |

---

## Running Locally (Stack Overview)

Because the application depends on server-side PHP execution and a local SQL database, it runs under **XAMPP** rather than static hosting platforms such as GitHub Pages or Netlify:

1. Start **Apache** and **MySQL** in the XAMPP Control Panel.
2. Place the project directory inside XAMPP's `htdocs/` folder.
3. Import the database schema and records in phpMyAdmin.
4. Open the project path in a browser via `http://localhost/`.

---

## Disclaimer

This is an unofficial, independent web development project created for educational and portfolio purposes, not the official portal of Chittagong Engineering University School and College. Real credentials, SQL exports, and private user records are excluded from this repository.
