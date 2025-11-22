# Phone & Gadget Repair Website (WordPress)

A complete WordPress-based website built for a phone, laptop, and gadget repair business, including dynamic pages, service sections, booking forms, and a clean responsive UI.

## Features
- Custom-designed WordPress theme for repair businesses
- Service listing for phone, tablet, laptop, and gadget repairs
- Responsive mobile-first layout
- Contact & inquiry forms
- SEO-friendly structure
- Easy to customize for any repair shop
- Clean admin panel for content updates

## Project Structure
phone-gadget-repair-wp/
│
├── wp-content/
│   ├── themes/
│   │   └── your-custom-theme/
│   └── plugins/
│       └── your-custom-plugin/
│
├── database/
│   └── site.sql
│
├── wp-config-sample.php
├── .gitignore
└── README.md

## Installation Instructions

### 1. Create a Local WordPress Setup
Use any local environment:
- LocalWP
- XAMPP / WAMP / MAMP
- Laragon
- Docker

Create an empty WordPress installation.

### 2. Copy Project Files
Copy the following into your local WordPress folder:

wp-content/themes/your-custom-theme  
wp-content/plugins/your-custom-plugin

### 3. Import Database
Open phpMyAdmin → Create a new database → Import:
database/site.sql

### 4. Update wp-config.php
Use wp-config-sample.php to create wp-config.php and add DB credentials.

### 5. Run the Website
Visit: http://localhost/your-folder/

## Developer
Mukesh Kumar  
Top-Rated Web & Mobile Developer  
Expert in WordPress, PHP, Laravel, Node.js & UI/UX
