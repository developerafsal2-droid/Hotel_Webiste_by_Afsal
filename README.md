# Aurora Grand Hotel Website

A modern, responsive and professional hotel website built using **HTML, CSS and JavaScript**. The design focuses on luxury, usability, smooth animations and mobile responsiveness..

## 📌 Project Overview

**Aurora Grand Hotel** is a frontend hotel website concept designed to provide visitors with a premium experience while browsing rooms, facilities, gallery images and hotel information.

The website includes a responsive navigation bar, hero section, room listings, booking form, amenities, gallery, testimonials and footer.

## ✨ Features

* Responsive design for desktop, tablet and mobile
* Modern luxury hotel UI
* Fixed navigation header
* Mobile hamburger menu
* Hero section with hotel background image
* Call-to-action buttons
* Room and suite cards
* Room pricing section
* Hotel amenities
* Image gallery
* Guest testimonial section
* Booking/availability form
* Check-in and check-out date validation
* Interactive booking notification
* Smooth scrolling
* Scroll-reveal animations
* Hover animations
* Accessibility-friendly reduced-motion support
* SEO-friendly meta description
* Clean and organized HTML, CSS and JavaScript

## 🛠️ Technologies Used

### HTML5

Used to create the structure and semantic content of the website.

### CSS3

Used for:

* Responsive layouts
* CSS Grid
* Flexbox
* Animations
* Transitions
* Hover effects
* Mobile responsiveness
* Modern UI styling

### JavaScript

Used for:

* Mobile navigation
* Scroll effects
* Header animation
* Scroll-reveal animations
* Booking form interaction
* Date validation
* Availability notification

### Google Fonts

The website uses:

* Playfair Display
* DM Sans

## 📂 Project Structure

```text
hotel-website/
│
├── index.html
└── README.md
```

The current project is intentionally simple and does not require a build tool or framework.

## 🚀 How to Run

### 1. Download the Project

Download the `index.html` file and place it inside a project folder.

Example:

```text
hotel-website/
├── index.html
└── README.md
```

### 2. Open the Website

Simply double-click:

```text
index.html
```

The website will open in your browser.

You can also use **VS Code + Live Server** for development.

### 3. Using VS Code

Open the project folder in VS Code.

Then install the **Live Server** extension if you do not already have it.

Right-click:

```text
index.html
```

and select:

```text
Open with Live Server
```

## 🎨 Website Sections

### 1. Navigation

The navigation contains:

* Home
* Rooms
* Experience
* Gallery
* Contact
* Book Your Stay

The navigation automatically changes appearance when the user scrolls.

### 2. Hero Section

The hero section introduces the hotel with:

* Luxury hotel background image
* Main heading
* Short description
* Reserve a Room button
* Explore Rooms button

### 3. Booking Section

Visitors can select:

* Check-in date
* Check-out date
* Number of guests
* Room type

The form currently demonstrates frontend interaction only.

It does **not** connect to a real hotel reservation database.

### 4. Rooms & Suites

The website contains three room types:

* Deluxe King
* Grand Suite
* Garden Residence

Each room includes:

* Image
* Description
* Price
* View button

### 5. Hotel Experience

This section introduces the hotel and explains its hospitality experience.

### 6. Amenities

The website displays facilities such as:

* Rooftop Dining
* Wellness Studio
* Infinity Pool
* 24/7 Concierge

### 7. Gallery

A responsive image gallery displays different areas of the hotel.

### 8. Guest Reviews

A testimonial section provides a sample guest review and rating.

### 9. Footer

The footer contains:

* Hotel information
* Navigation links
* Contact details
* Social links
* Copyright information

## 📱 Responsive Design

The website is designed to work on:

* Desktop
* Laptop
* Tablet
* Mobile phone

CSS media queries automatically adjust:

* Navigation
* Room cards
* Booking form
* Gallery
* Footer
* Typography
* Spacing

## ✨ Animations

The website uses CSS and JavaScript to create smooth animations.

### Scroll Reveal

Elements animate into view when the user scrolls down the page.

Different animation directions are available:

```css
.reveal
.reveal-left
.reveal-right
```

### Hover Effects

Room cards and buttons include hover interactions.

For example, room cards slightly move upward when the user hovers over them.

### Header Animation

The navigation header changes its background when the user scrolls.

## 🖼️ Images

The current website uses images from **Unsplash** through remote image URLs.

Therefore, an internet connection is recommended when viewing the website.

For a production website, replace these images with your hotel's own optimized images.

## ⚙️ Customization

You can easily change the hotel name by modifying:

```html
AURORA <span>GRAND</span>
```

You can also change:

```html
Aurora Grand Hotel
```

throughout the HTML file.

### Change Colors

The main colors are defined inside:

```css
:root
```

For example:

```css
--navy: #101923;
--gold: #c7a56b;
--cream: #f7f3eb;
```

You can modify these variables to create a different hotel brand.

## 💰 Changing Room Prices

Room prices can be changed directly inside the room cards.

Example:

```html
<strong>₹8,500</strong>
```

Change it to your required price.

## 📞 Changing Contact Information

Update the footer information:

```html
18 Grand Avenue, Kochi
+91 98765 43210
stay@auroragrand.com
```

with the actual hotel information.

## 🔐 Booking System

The current booking form is a **frontend demonstration**.

It does not actually:

* Save reservations
* Process payments
* Check room availability
* Send confirmation emails
* Store customer information

For a real hotel project, the frontend can later be connected to a backend such as:

```text
React / HTML
      ↓
Django / Node.js
      ↓
Database
      ↓
Booking System
```

A real system could include:

* Customer registration
* Room management
* Availability management
* Booking management
* Admin dashboard
* Payment integration
* Email confirmation

## 🌐 Deployment

Because this is a static HTML website, it can be deployed using services such as:

* GitHub Pages
* Netlify
* Vercel
* Cloudflare Pages
* Traditional web hosting

For GitHub Pages, push the project to a GitHub repository and enable GitHub Pages from the repository settings.

## 🔮 Future Improvements

Possible future features include:

* Real booking system
* Admin dashboard
* Room availability database
* Online payment
* Customer login
* Booking confirmation email
* Contact form
* Google Maps integration
* WhatsApp booking
* Multi-language support
* Dark/light theme
* More advanced GSAP animations
* Room details page
* Restaurant reservation system
* Customer reviews
* Hotel management dashboard

## 📄 License

This project is created as a hotel website frontend template.

You can customize the design, content, images and branding according to your project requirements.

---

## 👨‍💻 Author

**Aurora Grand Hotel Website**

Built with:

```text
HTML5
CSS3
JavaScript
```
