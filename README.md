# 🛍️ Shopping Website

### Modern E-Commerce Frontend Application

A modern, responsive, and interactive **E-Commerce Website** built with **React**, designed to provide users with a smooth and organized online shopping experience.

The application allows users to explore products, browse different collections, discover featured items, manage their shopping carts, and authenticate through an integrated login system.

It combines **React** for the user interface, **Redux** for centralized state management, **Auth0** for user authentication, **React Router** for navigation, and **Firebase** for contact form data storage.

Built with a component-based architecture, this project demonstrates practical frontend development, state management, authentication, and third-party service integration.

<p align="center">
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React"/>
  <img src="https://img.shields.io/badge/Redux-764ABC?style=for-the-badge&logo=redux&logoColor=white" alt="Redux"/>
  <img src="https://img.shields.io/badge/Auth0-EB5424?style=for-the-badge&logo=auth0&logoColor=white" alt="Auth0"/>
  <img src="https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black" alt="Firebase"/>
  <img src="https://img.shields.io/badge/React_Router-CA4245?style=for-the-badge&logo=reactrouter&logoColor=white" alt="React Router"/>
</p>

<p align="center">
  <strong>Product Discovery • Authentication • Shopping Cart • State Management • Responsive UI</strong>
</p>

---

## 📌 Table of Contents

- [Overview](#-overview)
- [Key Features](#-key-features)
- [Application Screenshots](#-application-screenshots)
- [Technology Stack](#-technology-stack)
- [Application Architecture](#-application-architecture)
- [Application Workflow](#-application-workflow)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [Core Development Concepts](#-core-development-concepts)
- [Learning Outcomes](#-learning-outcomes)
- [Future Improvements](#-future-improvements)
- [Author](#-author)

---

## 📖 Overview

The **Shopping Website** is a React-based e-commerce frontend application that provides users with an interactive platform for browsing products and managing their shopping experience.

The website organizes products into different sections, making it easier for users to discover available items, explore collections, and interact with product listings.

Redux manages shared application state and shopping cart operations, while Auth0 provides authentication functionality. React Router handles navigation between pages, and Firebase is integrated to store contact form submissions.

### Project Highlights

| Component | Technology / Functionality |
|---|---|
| Frontend Development | React |
| Authentication | Auth0 |
| State Management | Redux |
| Navigation | React Router |
| Shopping Cart | Redux |
| Contact Form Storage | Firebase |
| Application Type | E-Commerce Frontend |

---

## ✨ Key Features

### 🔐 1. User Authentication

Integrated **Auth0** to provide user authentication functionality.

- User sign-up and login.
- Authentication integration with the React application.
- Integration of Auth0 authentication into the frontend.

### 🛍️ 2. Product Browsing & Discovery

Provides an organized shopping interface that helps users explore available products and collections.

- **Category-Based Browsing:** Explore products according to their categories.
- **New Arrivals:** Dedicated section for newly added products.
- **Trending Products:** Displays selected trending products.
- **Top-Selling Products:** Highlights featured top-selling items.
- **Product Previews:** Interactive product displays with relevant information.
- **Collection Browsing:** Explore products through organized collections.

### 🛒 3. Shopping Cart Management

Implemented shopping cart functionality using **Redux** for centralized state management.

- **Add to Cart:** Add selected products to the shopping cart.
- **Remove from Cart:** Remove unwanted products.
- **Quantity Management:** Increase or decrease product quantities.
- **Dynamic Price Calculation:** Calculate product subtotals and update the total price.
- **Centralized Cart State:** Maintain shared cart information across application components.

### 🧭 4. Multi-Page Navigation

Implemented client-side navigation using **React Router**, allowing users to move between different sections without traditional full-page navigation.

| Page | Description |
|---|---|
| Home | Main landing page with featured products. |
| Shop | Browse available products. |
| Collection | Explore organized product collections. |
| About | Information about the shopping platform. |
| Contact | Contact form for user inquiries. |

### 📩 5. Contact Form Integration

Integrated **Firebase** to handle contact form submissions.

- Dedicated contact form interface.
- Collects user inquiries and messages.
- Stores submitted contact information using Firebase.

---

## 📸 Application Screenshots

The following screenshots demonstrate the website's interface across mobile and desktop layouts.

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

The project uses modern frontend technologies and third-party services to implement its core functionality.

### Technologies & Tools

<p>
  <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React"/>
  <img src="https://img.shields.io/badge/Redux-764ABC?style=flat-square&logo=redux&logoColor=white" alt="Redux"/>
  <img src="https://img.shields.io/badge/Auth0-EB5424?style=flat-square&logo=auth0&logoColor=white" alt="Auth0"/>
  <img src="https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black" alt="Firebase"/>
  <img src="https://img.shields.io/badge/React_Router-CA4245?style=flat-square&logo=reactrouter&logoColor=white" alt="React Router"/>
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript"/>
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML5"/>
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white" alt="CSS3"/>
</p>

### Technology Responsibilities

| Technology | Purpose |
|---|---|
| **React** | Builds the user interface using reusable components. |
| **Redux** | Manages centralized application state and shopping cart functionality. |
| **Auth0** | Provides user authentication functionality. |
| **Firebase** | Handles contact form data storage. |
| **React Router** | Manages client-side navigation between pages. |
| **JavaScript** | Implements application logic and interactivity. |
| **HTML5** | Defines the structure of the application. |
| **CSS3** | Handles styling and visual presentation. |

---

## 🏗️ Application Architecture

The application follows a **component-based frontend architecture**, where different technologies handle specific responsibilities.

React provides the main application interface, React Router manages page navigation, Redux handles shared state, Auth0 manages authentication, and Firebase stores contact form submissions.

### Architecture Diagram

```text
                       USER
                         |
                         v
                REACT APPLICATION
                         |
          +--------------+--------------+
          |              |              |
          v              v              v
     REACT ROUTER      REDUX           AUTH0
          |            STORE             |
          v              |               v
     APPLICATION         v          AUTHENTICATION
        PAGES       SHOPPING CART
          |
          v
     PRODUCT BROWSING
          |
          v
      CONTACT FORM
          |
          v
       FIREBASE
          |
          v
   CONTACT SUBMISSIONS
```

### Architecture Responsibilities

| Component | Responsibility |
|---|---|
| React Application | Renders the main frontend interface. |
| React Components | Organize the interface into reusable elements. |
| React Router | Handles navigation between application pages. |
| Redux Store | Manages shared application and shopping cart state. |
| Auth0 | Provides authentication functionality. |
| Firebase | Stores contact form submissions. |

---

## 🔄 Application Workflow

The application follows a straightforward workflow to support the shopping experience.

1. **User Access:** The user opens the shopping website.
2. **Authentication:** Users can sign up or log in through Auth0.
3. **Product Discovery:** Users explore available products and categories.
4. **Product Selection:** Users interact with product previews.
5. **Cart Management:** Selected products are added to the shopping cart.
6. **Quantity Updates:** Users increase or decrease product quantities.
7. **Price Calculation:** The application dynamically updates subtotals and the total price.
8. **Contact Submission:** Users submit inquiries through the contact form.
9. **Data Storage:** Firebase handles the storage of contact form submissions.

---

## 📁 Project Structure

The following is an illustrative representation of the application's organization. Actual filenames and directories may vary depending on the implementation.

```text
Shopping-Website/
│
├── public/
│
├── src/
│   │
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

Follow these steps to set up and run the project locally.

### Prerequisites

Make sure the following tools are installed:

- [Node.js](https://nodejs.org/)
- npm package manager
- [Git](https://git-scm.com/)
- Visual Studio Code or another code editor

### 1. Clone the Repository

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

The application integrates Auth0 and Firebase.

Before running the project:

- Configure your Auth0 application for authentication.
- Configure Firebase according to the existing contact form implementation.
- Provide the required configuration values to the application.

**Important:** Do not upload private credentials, authentication secrets, or sensitive configuration values to a public GitHub repository.

### 5. Start the Development Server

Use the command that matches your project's configuration.

**For Create React App:**

```bash
npm start
```

**For Vite:**

```bash
npm run dev
```

The application will be available at the local development URL displayed in your terminal.

---

## 🧠 Core Development Concepts

This project demonstrates practical implementation of several frontend development concepts:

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

Developing this project provided practical experience in:

- Building interactive user interfaces using React.
- Organizing frontend applications through reusable components.
- Managing application-wide state using Redux.
- Integrating authentication functionality with Auth0.
- Developing multi-page applications using React Router.
- Implementing shopping cart operations and dynamic calculations.
- Integrating Firebase for contact form data storage.
- Connecting multiple third-party services within a React application.
- Understanding the architecture and workflow of an e-commerce frontend application.

---

## 🔮 Future Improvements

Potential enhancements to extend the application's functionality include:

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

## 👨‍💻 Author

Developed as a frontend development project to gain practical experience in **React, Redux, user authentication, state management, and modern web application development**.

<p align="center">
  <strong>Building Practical Applications • Learning Through Implementation • Growing Through Technology 🚀</strong>
</p>

---

<p align="center">
  ⭐ If you find this project interesting, consider giving it a star!
</p>
