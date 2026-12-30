# 🛍️ Shopping Website

### A React-Based E-Commerce Frontend Application

A modern and interactive e-commerce frontend built with **React**. The application provides an organized shopping experience where users can browse products and collections, explore featured items, manage a shopping cart, and access the integrated authentication system.

The project brings together **React, Redux, Auth0, React Router, and Firebase** to demonstrate component-based development, centralized state management, user authentication, client-side navigation, and third-party service integration.

<p align="center">
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React">
  <img src="https://img.shields.io/badge/Redux-764ABC?style=for-the-badge&logo=redux&logoColor=white" alt="Redux">
  <img src="https://img.shields.io/badge/Auth0-EB5424?style=for-the-badge&logo=auth0&logoColor=white" alt="Auth0">
  <img src="https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black" alt="Firebase">
  <img src="https://img.shields.io/badge/React_Router-CA4245?style=for-the-badge&logo=reactrouter&logoColor=white" alt="React Router">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
</p>

<p align="center">
  <strong>Product Discovery · Authentication · Shopping Cart · State Management · Responsive UI</strong>
</p>

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Key Features](#-key-features)
- [Application Screenshots](#-application-screenshots)
- [Technology Stack](#️-technology-stack)
- [Application Architecture](#️-application-architecture)
- [Application Workflow](#-application-workflow)
- [Project Structure](#-project-structure)
- [Getting Started](#️-getting-started)
- [Core Development Concepts](#-core-development-concepts)
- [Learning Outcomes](#-learning-outcomes)
- [Future Improvements](#-future-improvements)

---

## 📖 Overview

**Shopping Website** is a React-based e-commerce frontend designed to make product discovery and shopping cart management simple and interactive.

Products are presented through different sections, including new arrivals, trending products, top-selling items, and collections. The application also provides user authentication through Auth0 and a contact form integrated with Firebase.

### Project Highlights

| Area | Implementation |
|---|---|
| Application Type | E-Commerce Frontend |
| User Interface | React |
| Programming Language | JavaScript |
| State Management | Redux |
| Authentication | Auth0 |
| Navigation | React Router |
| Shopping Cart | Redux |
| Contact Form Storage | Firebase |
| Styling | CSS3 |

### How the Technologies Work Together

- **React** builds the interface with reusable components.
- **Redux** manages shared application state and shopping cart operations.
- **Auth0** provides user authentication.
- **React Router** handles navigation between pages.
- **Firebase** stores contact form submissions.

---

## ✨ Key Features

### 🔐 1. User Authentication

The application integrates **Auth0** for user authentication.

- User sign-up and login.
- Authentication integrated into the React application.

### 🛍️ 2. Product Browsing and Discovery

Users can explore products through organized sections and collections.

- **Category Browsing:** Explore products by category.
- **New Arrivals:** View newly added products.
- **Trending Products:** Discover selected trending items.
- **Top-Selling Products:** Explore featured top-selling items.
- **Product Previews:** View product information through interactive displays.
- **Collections:** Browse products grouped into collections.

### 🛒 3. Shopping Cart Management

Shopping cart operations are managed with **Redux**, making shared cart information available across application components.

- **Add to Cart:** Add selected products to the cart.
- **Remove from Cart:** Remove products from the cart.
- **Quantity Management:** Increase or decrease product quantities.
- **Dynamic Price Calculation:** Calculate subtotals and update the total price.
- **Centralized Cart State:** Maintain cart information in shared application state.

### 🧭 4. Multi-Page Navigation

**React Router** provides client-side navigation between the application's pages.

| Page | Description |
|---|---|
| Home | Main landing page with featured products. |
| Shop | Browse available products. |
| Collection | Explore organized product collections. |
| About | Read information about the shopping platform. |
| Contact | Submit inquiries through the contact form. |

### 📩 5. Contact Form Integration

The contact form uses **Firebase** to handle submitted inquiries.

- Dedicated contact form interface.
- Collects user inquiries and messages.
- Stores submitted contact information using Firebase.

---

## 📸 Application Screenshots

The screenshots below show the application's mobile and desktop interfaces.

### 📱 Mobile Interface

<p align="center">
  <img src="https://github.com/user-attachments/assets/58decfe2-0fa7-4887-ae63-bbbc3b1ccb90" alt="Shopping Website Mobile Interface" width="320">
</p>

### 🖥️ Desktop Interface

**Homepage**

<p align="center">
  <img src="https://github.com/user-attachments/assets/c46ec60d-98c6-4404-9601-e4c7a51726c5" alt="Shopping Website Homepage" width="100%">
</p>

**Product Section**

<p align="center">
  <img src="https://github.com/user-attachments/assets/1451cc48-c0e5-4737-ba6c-4e25ac3a67dd" alt="Shopping Website Product Section" width="100%">
</p>

**Application Interface**

<p align="center">
  <img src="https://github.com/user-attachments/assets/6a4f8371-e0b6-43ad-8bbc-293a1bb572c8" alt="Shopping Website Application Interface" width="100%">
</p>

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| **React** | Builds the user interface using reusable components. |
| **Redux** | Manages centralized application state and shopping cart functionality. |
| **Auth0** | Provides user authentication functionality. |
| **Firebase** | Handles contact form data storage. |
| **React Router** | Manages client-side navigation. |
| **JavaScript** | Implements application logic and interactivity. |
| **HTML5** | Defines the structure of the application. |
| **CSS3** | Handles styling and visual presentation. |

---

## 🏗️ Application Architecture

The application follows a **component-based frontend architecture**. Each technology is responsible for a particular part of the application:

- React renders the user interface and reusable components.
- React Router manages navigation between application pages.
- Redux maintains shared application state and shopping cart data.
- Auth0 provides authentication functionality.
- Firebase handles contact form submissions.

### Architecture Diagram

```text
                         USER
                           |
                           v
                   REACT APPLICATION
                           |
          +----------------+----------------+
          |                |                |
          v                v                v
     REACT ROUTER        REDUX             AUTH0
          |              STORE               |
          v                |                 v
   APPLICATION PAGES       v          AUTHENTICATION
          |          SHOPPING CART
          |
          +------ PRODUCT BROWSING
          |
          +------ CONTACT FORM
                         |
                         v
                      FIREBASE
                         |
                         v
                CONTACT SUBMISSIONS
```

---

## 🔄 Application Workflow

The main application workflow is:

1. **User Access:** The user opens the shopping website.
2. **Authentication:** Users can sign up or log in through Auth0.
3. **Product Discovery:** Users explore products, categories, and collections.
4. **Product Selection:** Users interact with product previews.
5. **Cart Management:** Selected products are added to the shopping cart.
6. **Quantity Updates:** Users increase or decrease product quantities.
7. **Price Calculation:** The application updates product subtotals and the total price.
8. **Contact Submission:** Users submit inquiries through the contact form.
9. **Data Storage:** Firebase handles the storage of contact form submissions.

---

## 📁 Project Structure

The following is an **illustrative structure** based on the application's described features. Actual filenames and directories may differ in the repository.

```text
Shopping-Website/
│
├── public/
│
├── src/
│   ├── components/
│   │   ├── Navbar/
│   │   ├── Footer/
│   │   ├── Product/
│   │   └── Other Reusable Components/
│   │
│   ├── pages/
│   │   ├── Home/
│   │   ├── Shop/
│   │   ├── Collection/
│   │   ├── About/
│   │   └── Contact/
│   │
│   ├── redux/
│   │   └── Store and Cart State
│   │
│   ├── assets/
│   │
│   ├── App.jsx
│   └── main.jsx
│
├── package.json
└── README.md
```

---

## ⚙️ Getting Started

Follow these steps to run the project locally.

### Prerequisites

Make sure the following tools are installed:

- [Node.js](https://nodejs.org/)
- npm (included with Node.js)
- [Git](https://git-scm.com/)
- Visual Studio Code or another code editor

### 1. Clone the Repository

Replace the placeholder with your repository URL.

```bash
git clone YOUR_REPOSITORY_URL
```

### 2. Open the Project Folder

```bash
cd YOUR_PROJECT_FOLDER
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Configure Auth0 and Firebase

This application uses Auth0 for authentication and Firebase for contact form submissions.

Before starting the application:

- Configure an Auth0 application for the project.
- Configure Firebase according to the contact form implementation.
- Add the required configuration values using the approach expected by the project.

**Security note:** Do not commit private credentials, authentication secrets, or sensitive configuration values to a public repository. Use the configuration method recommended by the relevant service and the project.

### 5. Start the Development Server

Use the command that matches the setup in your `package.json`.

**For Create React App:**

```bash
npm start
```

**For Vite:**

```bash
npm run dev
```

The terminal will display the local URL where the application is running.

---

## 🧠 Core Development Concepts

This project demonstrates practical use of the following frontend development concepts:

- Component-Based Architecture
- Reusable React Components
- Centralized State Management
- Client-Side Routing
- User Authentication
- Third-Party Service Integration
- Shopping Cart Operations
- Dynamic Price Calculations
- Responsive User Interface Development
- Frontend Application Architecture

---

## 📚 Learning Outcomes

Working on this project provided practical experience in:

- Building interactive user interfaces with React.
- Organizing an application using reusable components.
- Managing application-wide state with Redux.
- Integrating authentication using Auth0.
- Developing multi-page applications with React Router.
- Implementing shopping cart operations and dynamic calculations.
- Integrating Firebase for contact form data storage.
- Connecting third-party services within a React application.
- Understanding the structure and workflow of an e-commerce frontend.

---

## 🔮 Future Improvements

The following features could be added to extend the application:

- [ ] Implement product search functionality.
- [ ] Add advanced product filtering and sorting.
- [ ] Develop a dedicated checkout interface.
- [ ] Integrate an online payment gateway.
- [ ] Implement user-specific order history.
- [ ] Add product reviews and ratings.
- [ ] Improve loading states and error handling.
- [ ] Develop detailed product information pages.
- [ ] Improve accessibility and overall user experience.
- [ ] Further optimize responsive layouts across devices.

---

<p align="center">
  <strong>Thank you for visiting my project!</strong>
</p>

<p align="center">
  ⭐ If you find this project interesting, consider giving the repository a star!
</p>
