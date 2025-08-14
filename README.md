# Charity Website

A comprehensive web platform designed to connect donors with various charitable causes and facilitate charitable giving.

## 🌟 Features

- **Multi-Category Charity Support**: Support for different types of charities including:
  - Health & Medical charities
  - Food & Hunger relief
  - Personal needs assistance
- **User Authentication**: Complete sign-up, login, and profile management system
- **Interactive Messaging**: Built-in messaging system for communication
- **Responsive Design**: Mobile-friendly interface that works across all devices
- **Profile Management**: Users can create and edit their profiles
- **Charity Pages**: Dedicated pages for different charity categories

## 🚀 Getting Started

### Prerequisites

- A modern web browser (Chrome, Firefox, Safari, Edge)
- Basic web server (optional, for local development)

### Installation

1. Clone the repository:
```bash
git clone https://github.com/anas2001abdullah/CharityWebsite.git
```

2. Navigate to the project directory:
```bash
cd CharityWebsite
```

3. Open `index.html` in your web browser or serve it using a local web server.

### Using a Local Server (Recommended)

For better development experience, you can use a local server:

```bash
# Using Python 3
python -m http.server 8000

# Using Node.js (if you have http-server installed)
npx http-server

# Using PHP
php -S localhost:8000
```

Then open `http://localhost:8000` in your browser.

## 📁 Project Structure

```
CharityWebsite/
├── index.html                          # Main landing page
├── home.html                           # Home page
├── sign-up.html                        # User registration
├── Profile.html                        # User profile page
├── edit-profile.html                   # Profile editing
├── messages.html                       # Messaging interface
├── message-details.html                # Message details view
├── Health-Charity-page.html            # Health charity page
├── food-charity-page.html              # Food charity page
├── PersonalNeeds-charity-page.html     # Personal needs charity page
├── reset-password.html                 # Password reset
├── Gmail-message.html                  # Email message template
├── CSS Files/
│   ├── home_style.css                  # Home page styles
│   ├── sign-up_style.css               # Sign-up page styles
│   ├── Profile_style.css               # Profile page styles
│   ├── charity-page_style.css          # Charity pages styles
│   ├── messages_style.css              # Messaging styles
│   ├── NavigationBar.css               # Navigation styles
│   ├── Footer.css                      # Footer styles
│   └── Charities-list.css              # Charity list styles
├── JavaScript Files/
│   ├── home.js                         # Home page functionality
│   ├── sign-up.js                      # Registration functionality
│   ├── login.js                        # Login functionality
│   ├── Profile.js                      # Profile management
│   ├── charity-page.js                 # Charity page interactions
│   ├── health-charity-page.js          # Health charity specific
│   ├── messages.js                     # Messaging functionality
│   └── navigationBar.js                # Navigation functionality
├── images/                             # Image assets
├── font awesome lib/                   # Font Awesome icons
└── README.md                           # Project documentation
```

## 🎨 Technologies Used

- **HTML5**: Semantic markup and structure
- **CSS3**: Styling and responsive design
- **JavaScript**: Interactive functionality and DOM manipulation
- **Font Awesome**: Icons and visual elements

## 🌐 Pages Overview

- **Landing Page** (`index.html`): Welcome page with navigation to main features
- **Home** (`home.html`): Main dashboard after login
- **Authentication**: Sign-up, login, and password reset functionality
- **Profile Management**: View and edit user profiles
- **Charity Pages**: Dedicated pages for different charity categories
- **Messaging System**: Internal communication between users

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

**Made with ❤️ for charitable causes**
