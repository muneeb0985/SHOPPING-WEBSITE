# 🛍️ Shopping Website

### Modern E-Commerce Frontend Application

A modern and interactive **e-commerce frontend application** built with **React**, designed to provide users with a smooth and convenient online shopping experience.

The application combines secure user authentication, centralized state management, product browsing, shopping cart functionality, and third-party service integration to deliver essential features of an online shopping platform.

It integrates **Auth0** for user authentication, **Redux** for centralized application state management, **React Router** for navigation, and **Firebase** for storing contact form submissions.

<p align="center">
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React"/>
  <img src="https://img.shields.io/badge/Redux-764ABC?style=for-the-badge&logo=redux&logoColor=white" alt="Redux"/>
  <img src="https://img.shields.io/badge/Auth0-EB5424?style=for-the-badge&logo=auth0&logoColor=white" alt="Auth0"/>
  <img src="https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black" alt="Firebase"/>
  <img src="https://img.shields.io/badge/React_Router-CA4245?style=for-the-badge&logo=reactrouter&logoColor=white" alt="React Router"/>
</p>

<p align="center">
  <strong>Product Discovery • Authentication • Shopping Cart • State Management</strong>
</p>

---

## 📌 Table of Contents

- [Overview](#-overview)
- [Key Features](#-key-features)
- [Application Screenshots](#-application-screenshots)
- [Technology Stack](#-technology-stack)
- [Application Architecture](#-application-architecture)
- [Project Workflow](#-project-workflow)
- [Getting Started](#-getting-started)
- [Project Objectives](#-project-objectives)
- [Learning Outcomes](#-learning-outcomes)
- [Future Improvements](#-future-improvements)
- [Author](#-author)

---

## 📖 Overview

The **Shopping Website** is a frontend e-commerce application developed using React and modern JavaScript technologies.

The application provides an organized shopping interface where users can explore products, browse different categories, view product information, and manage their shopping cart.

It also integrates external services to support authentication and contact form submissions.

### Project Highlights

| Feature | Implementation |
|---|---|
| User Authentication | Auth0 |
| Application Interface | React |
| Navigation | React Router |
| State Management | Redux |
| Shopping Cart | Redux |
| Contact Form Storage | Firebase |
| Application Type | E-Commerce Frontend |

---

## ✨ Key Features

### 🔐 1. Authentication & Navigation

The application provides authentication functionality and structured navigation between different sections.

- **User Authentication:** Integrates Auth0 for user sign-up and login functionality.
- **Dynamic Navigation:** Uses React Router for navigation without requiring traditional page reloads.
- **Multiple Pages:** Includes Home, Shop, Collection, About, and Contact pages.
- **Organized Navigation:** Provides access to the main sections of the shopping application.

### 🛍️ 2. Product Browsing & Discovery

The application provides organized product sections to improve product discovery.

- **Category Filtering:** Allows users to browse products based on their categories.
- **Featured Products:** Displays dedicated sections for New Arrivals, Trending Products, and Top-Selling Items.
- **Product Details:** Provides interactive product previews with relevant product information.
- **Organized Product Display:** Presents products through structured sections for convenient browsing.

### 🛒 3. Shopping Cart Management

Shopping cart functionality allows users to manage selected products and quantities.

- **Add Products:** Add products to the shopping cart.
- **Remove Products:** Remove unwanted products from the cart.
- **Quantity Management:** Increase or decrease product quantities.
- **Dynamic Price Calculation:** Automatically calculates subtotals and updates the total price based on selected products and quantities.
- **Centralized Cart State:** Uses Redux to maintain shopping cart data consistently across application components.

### 📩 4. Contact Form Integration

The application integrates Firebase to handle contact form submissions.

- **Contact Form:** Provides a dedicated interface for users to submit inquiries and messages.
- **Firebase Integration:** Stores submitted contact form information using Firebase.

---

## 📸 Application Screenshots

The following screenshots demonstrate the application's interface across mobile and desktop layouts.

### 📱 Mobile Interface

<p align="center">
  <img src="https://github.com/user-attachments/assets/58decfe2-0fa7-4887-ae63-bbbc3b1ccb90" alt="Shopping Website Mobile Interface" width="320"/>
</p>

### 🖥️ Desktop Interface

**Homepage**

<p align="center">
  <img src="https://github.com/user-attachments/assets/c46ec60d-98c6-4404-9601-e4c7a51726c5" alt="Shopping Website Homepage" width="100%"/>
</p>

**Product Section**

<p align="center">
  <img src="https://github.com/user-attachments/assets/1451cc48-c0e5-4737-ba6c-4e25ac3a67dd" alt="Shopping Website Product Section" width="100%"/>
</p>

**Application Interface**

<p align="center">
  <img src="https://github.com/user-attachments/assets/6a4f8371-e0b6-43ad-8bbc-293a1bb572c8" alt="Shopping Website Application Interface" width="100%"/>
</p>

---

## 🛠️ Technology Stack

The application uses modern frontend technologies and third-party services to implement its core functionality.

<p>
  <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React"/>
  <img src="https://img.shields.io/badge/Redux-764ABC?style=flat-square&logo=redux&logoColor=white" alt="Redux"/>
  <img src="https://img.shields.io/badge/Auth0-EB5424?style=flat-square&logo=auth0&logoColor=white" alt="Auth0"/>
  <img src="https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black" alt="Firebase"/>
  <img src="https://img.shields.io/badge/React_Router-CA4245?style=flat-square&logo=reactrouter&logoColor=white" alt="React Router"/>
</p>

| Technology | Purpose |
|---|---|
| **React** | Builds the user interface using reusable components. |
| **Redux** | Manages centralized application state and shopping cart functionality. |
| **Auth0** | Handles user authentication and login functionality. |
| **Firebase** | Stores contact form submissions. |
| **React Router** | Manages navigation and routing between application pages. |

### Core Development Concepts

- Component-Based Architecture
- Reusable UI Components
- Centralized State Management
- Client-Side Routing
- User Authentication
- Third-Party Service Integration
- Dynamic Shopping Cart Calculations
- Frontend Application Development

---

## 🏗️ Application Architecture

The application combines different technologies, with each responsible for a particular part of the shopping experience.

```text
                 User
                   |
                   v
            React Frontend
                   |
          +--------+--------+
          |        |        |
          v        v        v
       Pages    Redux     Auth0
          |     Store       |
          |        |        |
          v        v        v
      Product   Shopping  User
      Browsing    Cart    Login
          |
          v
      Contact Form
          |
          v
       Firebase
          |
          v
   Contact Submissions
```

### Architecture Responsibilities

| Component | Responsibility |
|---|---|
| React Frontend | Displays the application interface. |
| React Router | Handles navigation between pages. |
| Redux Store | Manages shared application and cart state. |
| Auth0 | Provides user authentication. |
| Firebase | Stores contact form submissions. |

---

## 🔄 Project Workflow

The main shopping workflow can be summarized as follows:

1. **User Access:** The user opens the shopping website.
2. **Authentication:** Users can access the authentication functionality through Auth0.
3. **Product Discovery:** Users explore available products and categories.
4. **Product Selection:** Users interact with product previews.
5. **Cart Management:** Selected products are added to the shopping cart.
6. **Quantity Updates:** Users can increase or decrease product quantities.
7. **Price Calculation:** The application updates subtotals and the cart total.
8. **Contact Submission:** Users can submit inquiries through the contact form, which integrates with Firebase.

---

## ⚙️ Getting Started

Follow these steps to run the application locally.

### Prerequisites

- Node.js
- npm package manager
- Git
- Visual Studio Code or another code editor

### 1. Clone the Repository

Replace the repository URL with your actual GitHub repository URL.

```bash
git clone <repository-url>
```

### 2. Navigate to the Project Directory

```bash
cd <project-folder>
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Configure Third-Party Services

The application uses Auth0 and Firebase.

Before running the application, make sure the required configuration values for these services are available in the project according to its existing implementation.

- Configure the Auth0 application for authentication.
- Configure Firebase for contact form submissions.

Do not commit private credentials or sensitive configuration values to a public repository.

### 5. Start the Development Server

```bash
npm start
```

If the project was created using Vite, use:

```bash
npm run dev
```

*Use the command defined in your project's `package.json`.*

---

## 🎯 Project Objectives

The primary objective of this project is to develop a modern e-commerce frontend while gaining practical experience with React development, component-based architecture, state management, authentication, and third-party service integration.

The project focuses on:

- Implementing essential online shopping functionality.
- Building reusable and organized React components.
- Managing application-wide state using Redux.
- Integrating user authentication through Auth0.
- Implementing multi-page navigation using React Router.
- Managing shopping cart operations and dynamic price calculations.
- Connecting Firebase for contact form data storage.
- Understanding how multiple technologies work together in a frontend application.

---

## 📚 Learning Outcomes

Through this project, I gained practical experience in:

- Developing reusable UI components using React.
- Managing application-wide state using Redux.
- Implementing user authentication with Auth0.
- Creating multi-page applications using React Router.
- Building shopping cart functionality with dynamic calculations.
- Integrating Firebase for form data storage.
- Connecting multiple third-party services within a frontend application.
- Organizing frontend application functionality into separate components.
- Understanding the architecture of an e-commerce frontend.

---

## 🔮 Future Improvements

Potential enhancements for the application include:

- [ ] Add product search functionality.
- [ ] Improve product filtering and sorting.
- [ ] Add a dedicated checkout interface.
- [ ] Integrate a payment gateway.
- [ ] Add user-specific order history.
- [ ] Improve responsive design across different devices.
- [ ] Add product reviews and ratings.
- [ ] Improve loading states and error handling.
- [ ] Add more advanced product detail pages.
- [ ] Improve accessibility and overall user experience.

---

## 👨‍💻 Author

Developed as a frontend development project to strengthen practical skills in **React, Redux, authentication, application architecture, and modern web development**.

<p align="center">
  <strong>Building practical applications and learning through implementation. 🚀</strong>
</p>
