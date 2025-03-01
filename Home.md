# Viet Vibe Foundation - Main Web Project

## Introduction

Welcome to the Viet Vibe Foundation's main web project repository! This project serves as the official website for the foundation, and it is a collaborative effort. The following instructions will guide you on how to contribute, deploy, and maintain the web project.

---

## Table of Contents

1. [Getting Started](#getting-started)
2. [Contributing to the Project](#contributing-to-the-project)
3. [Environment Setup](#environment-setup)
4. [Deployment Instructions](#deployment-instructions)
5. [React Coding for Accessibility](#react-coding-for-accessibility)
6. [Domain and Database Configuration](#domain-and-database-configuration)
7. [Code Formatting](#code-formatting)
8. [Translation and Localization](#translation-and-localization)
9. [Image, Font, and CSS Optimization](#image-font-and-css-optimization)

---

## Getting Started

To get started with the Viet Vibe Foundation web project, please follow the instructions below:

1. **Clone the Repository:**
   - Make sure you clone the repository from the `dev` branch for development.
   
2. **Installation:**
   - Follow the instructions in the README file for environment installation steps.

3. **Environment Variables:**
   - Make sure you have the necessary environment variables set up. These can be found in the [**Env Doc**](https://docs.google.com/spreadsheets/d/1HWzT14xOBQg8zwtJ3RfTpdCH8ENshvoSRAO7LeGP1IM/edit?usp=sharing) (only accessible to officers with a VVF Gmail account).

---

## Contributing to the Project

To contribute to the project, please follow these steps:

1. **Request Invitation:**
   - If you are not yet a contributor, please ask @Khai Hung for an invitation to the repository.

2. **Branching Strategy:**
   - Always clone the code from the `dev` branch to a new branch for development.
   - When your work is complete, make a pull request to the `dev` branch.

3. **Pull Request:**
   - Make sure that all checks pass before submitting a pull request.
   - Assign @shiro102 as the reviewer for your pull request.

---

## Environment Setup

1. **Environment Variables:**
   - The project will not run if environment variables are missing in `.env`. Ensure you check the **Env Doc** for the correct environment variable configurations.
   - Only officers with a VVF Gmail account have access to the environment variables.

---

## Deployment Instructions

1. **AWS Account:**
   - **Account:** admin.tech@vietvibe.org
   - **Password:** Available in the **Credentials Doc**.

2. **Production Site:**
   - The production site is automatically integrated with the GitHub `dev` branch and will update when changes are made.
   - **Production Site URL:** [https://www.vietvibe.org/](https://www.vietvibe.org/)

---

## React Coding for Accessibility

As part of our commitment to accessibility, please ensure that all components use WAI-ARIA standards whenever possible. Below are some resources and guidelines:

1. **WAI-ARIA Guidelines:**
   - Use WAI-ARIA attributes for accessibility in all React components.
   - For more info and best practices, refer to the following links:
     - [React Accessibility Documentation](https://legacy.reactjs.org/docs/accessibility.html)
     - [Improving Accessibility in React](https://tusharkale.medium.com/improving-accessibility-in-react-fb48b553f10f)
     - [Canadian Website Accessibility Guidelines](https://hostingcanada.org/canadian-website-accessibility-guidelines/)

---

## Domain and Database Configuration

### Zoho (Domain Configurations)
1. **Account:** tech.zoho@vietvibe.org (User role)
2. **Password:** Available in **Credentials Doc**.
3. **Admin Console and Mail Console** available for configuration.

### PostgreSQL (Neon Database)
1. **Account:** admin.tech@vietvibe.org (Login via Google)
2. **Password:** Available in **Credentials Doc**.
3. **Connection Strings:** Available in **Env Doc**.
4. **To access the database:**
   - Run `npx prisma studio` after ensuring the connection strings are in `.env`.

---

## Code Formatting

1. **Prettier Formatter:**
   - We are using **Prettier** to format our code. To use it:
     - In VS Code, go to Extensions → Search for "Prettier - Code Formatter".
     - Use the shortcut `Alt + Shift + F` to format the code.

---

## Translation and Localization

### i18nexus for Translation Management
1. **Join the Project:**
   - Request an invitation to join the **VVF-Web** project in i18nexus if you don’t have access yet.
   
2. **Translation Workflow:**
   - For each new component, add translations by using `initTranslation` or `useTranslation` based on the component type.
   - Use `i18nexus` to manage translation strings. It automatically translates to Vietnamese and French.

   Steps for translations:
   - Add new strings in English in **String Management**.
   - Confirm translations in Vietnamese (French is optional).
   - Pull the changes locally using `i18nexus pull` or restart the dev server with `yarn dev`.

---

## Image, Font, and CSS Optimization

### Images
1. **Storage:**
   - All images should be stored in **Google Drive**.
   - Embed images in the code using the format:
     ```
     https://drive.google.com/thumbnail?id=xxl&sz=w1000
     ```
   - The `xxl` is the image ID, and `sz=w1000` ensures the image size is optimized.

2. **Font Usage:**
   - Use **_only _** fonts from `lib/ui/fonts`. They are Google font library suited for web development
   - There are two main fonts:
     - Header font: [Tai Heritage Pro](https://fonts.google.com/specimen/Tai+Heritage+Pro)
     - Text font: [Roboto](https://fonts.google.com/specimen/Roboto)
   - We will use them using CSS variables (Please refer to "lib/ui/css/header.css" for more info)

3. **CSS Optimization:**
   - Group related font and styling rules together in the CSS (in this folder "lib/ui/css").
   - Check for existing styles before creating new ones to avoid duplication.
![image](https://github.com/user-attachments/assets/e291e283-0238-43bf-bfc9-5b370d6303fa)
