# 🏨 StayEase — Hotel & Accommodation Listing Platform

### Find Your Stay. Share Your Space.

StayEase is a full-stack hotel and accommodation listing platform inspired by modern property rental applications. It allows users to explore available properties, create their own listings, upload property images, manage their properties, share reviews, and discover locations through an interactive map.

Built with **Node.js, Express.js, MongoDB, and EJS**, this project demonstrates practical full-stack development, authentication, database management, cloud image storage, and third-party API integration.

---

## 🌐 Live Demo & Repository

<p align="center">
  <a href="https://stayease-3azh.onrender.com/listings">
    <img src="https://img.shields.io/badge/🚀_Explore_StayEase-Live_Demo-16A34A?style=for-the-badge" alt="Live Demo"/>
  </a>
</p>

---

## ✨ Key Features

### 🏡 Property Listings
- Browse available accommodation and property listings.
- View detailed property information.
- Search and explore properties.
- Create new property listings.
- Edit and delete your own listings.

### 🔐 Authentication & Authorization
- User registration and login.
- Authentication using Passport.js.
- Session-based user authentication.
- Authorization to protect listing management operations.
- Secure password authentication through Passport Local Mongoose.

### 🖼️ Image Uploads
- Upload property images.
- Store and manage images using Cloudinary.
- Display property images in listing pages.

### ⭐ Reviews & Ratings
- Add reviews to property listings.
- Rate properties.
- Display user feedback.
- Validate review submissions.

### 📍 Interactive Maps
- View property locations using Mapbox.
- Integrate location-based information into property listings.

### ⚙️ Additional Features
- Flash messages for success and error notifications.
- Joi validation for listing and review data.
- RESTful routing.
- Responsive user interface.
- MongoDB Atlas database integration.
- Centralized error handling and custom error pages.

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| HTML5 | Page structure |
| CSS3 | Styling and responsive layouts |
| JavaScript | Client-side functionality |
| Bootstrap | Responsive UI components |
| EJS | Server-side rendering and dynamic templates |
| Node.js | JavaScript runtime |
| Express.js | Backend framework and routing |
| MongoDB Atlas | Cloud database |
| Mongoose | MongoDB object data modeling |
| Passport.js | User authentication |
| Express Session | Session management |
| Connect-Mongo | Persistent session storage |
| Connect-Flash | Flash messages |
| Joi | Data validation |
| Cloudinary | Property image storage |
| Multer | Handling file uploads |
| Mapbox | Interactive maps |
| Render | Application deployment |

---

## 🏗️ Application Architecture

StayEase follows an MVC-inspired architecture that separates application responsibilities into different modules.

- **Models:** Define MongoDB schemas and manage database operations.
- **Controllers:** Handle application logic and process requests.
- **Routes:** Define application endpoints and connect them to controllers.
- **Views:** Render dynamic pages using EJS templates.
- **Middleware:** Handle authentication, authorization, validation, and other request processing.
- **Utilities:** Provide reusable helper functions and error handling.

---

## 📂 Project Structure

```text
StayEase/
│
├── Models/              # Mongoose models and schemas
│
├── controller/          # Application controllers
│
├── init/                # Database initialization and sample data
│
├── public/              # Static assets
│   ├── css/             # Stylesheets
│   ├── js/              # Client-side JavaScript
│   └── ...              # Images and other assets
│
├── routes/              # Express routes
│
├── utils/               # Helper functions and custom errors
│
├── views/               # EJS templates
│
├── app.js               # Main application entry point
├── cloudConfig.js       # Cloudinary configuration
├── middleware.js        # Authentication and validation middleware
├── schema.js            # Joi validation schemas
├── package.json         # Project dependencies
├── package-lock.json
└── .gitignore
```

---

## 🚀 Getting Started

Follow these steps to run StayEase locally.

### 1. Clone the repository

```bash
git clone https://github.com/VanshhhOnGH/StayEase.git
```

### 2. Navigate to the project directory

```bash
cd StayEase
```

### 3. Install dependencies

```bash
npm install
```

### 4. Configure environment variables

Create a `.env` file in the root directory and add your own credentials:

```env
ATLASDB_URL=your_mongodb_atlas_connection_string
SECRET=your_session_secret

CLOUD_NAME=your_cloudinary_cloud_name
API_KEY=your_cloudinary_api_key
API_SECRET=your_cloudinary_api_secret
```

Configure your Mapbox access token using the environment variable name expected by the
