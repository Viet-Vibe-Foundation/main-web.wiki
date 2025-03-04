# Viet Vibe Foundation - Main Web Project

## Introduction

Welcome to the Viet Vibe Foundation's main web project repository! This project serves as the official website for our foundation, which is made by a collaborative effort of VVF's dev team. The following instructions will guide you on how to contribute, deploy, and maintain the web project.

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
   - Follow the instructions in the README file for the environment's installation steps.

3. **Environment Variables:**
   - Make sure you have the necessary environment variables set up. These can be found in the [**Env Doc**](https://docs.google.com/spreadsheets/d/1HWzT14xOBQg8zwtJ3RfTpdCH8ENshvoSRAO7LeGP1IM/edit?usp=sharing) (only accessible to officers with a VVF Gmail account).

---

## Contributing to the Project

To contribute to the project, please follow these steps:

1. **Request Invitation:**
   - If you are not yet a contributor, please ask Khai Hung for an invitation to the repository (through Discord dev channel or private message).

2. **Branching Strategy:**
   - _**Always**_ clone the code from the `dev` branch to a new branch for development.
   - When your work is complete, make a pull request to the `dev` branch.

3. **Pull Request:**
   - Make sure that all checks pass before submitting a pull request.
   ![image](https://github.com/user-attachments/assets/30f67fa3-b284-4576-a23e-268f52368cc3)
   - _**Always**_ check and test your code in the preview of at least one of the builds of Amplify and Vercel (preferably Amplify because we host our main web there)
   - Assign shiro102 as the reviewer for your pull request.

---

## Deployment Instructions

1. **AWS Account:**
   - **Account:** admin.tech@vietvibe.org
   - **Password:** Available in the [**Credentials Doc**](https://docs.google.com/spreadsheets/d/1my1Zc9_Un7eTqTuCPq15j6l3JaTWjnjFYI3dSljMqXo/edit?usp=sharing).

2. **Production Site:**
   - The production site is automatically integrated with the GitHub `dev` branch and will update when changes are made.
   - **Production Site URL:** [https://www.vietvibe.org/](https://www.vietvibe.org/)

---

## Domain and Database Configuration

### Zoho (Domain Configurations)
1. **Account:** tech.zoho@vietvibe.org (User role)
2. **Password:** Available in [**Credentials Doc**](https://docs.google.com/spreadsheets/d/1my1Zc9_Un7eTqTuCPq15j6l3JaTWjnjFYI3dSljMqXo/edit?usp=sharing).
3. **[Admin Console](https://mailadmin.zoho.com/cpanel/home.do)** for admin-level configurations.
4. **[Mail Console](https://mail.zoho.com/)** for email receipt (we will _not use_ Zoho mail as we already have Google Workspace email )

### PostgreSQL (Neon Database)
1. **Account:** admin.tech@vietvibe.org (Login via Google)
2. **Password:** Available in [**Credentials Doc**](https://docs.google.com/spreadsheets/d/1my1Zc9_Un7eTqTuCPq15j6l3JaTWjnjFYI3dSljMqXo/edit?usp=sharing).
3. **Connection Strings:** Available in [**Env Doc**](https://docs.google.com/spreadsheets/d/1HWzT14xOBQg8zwtJ3RfTpdCH8ENshvoSRAO7LeGP1IM/edit?usp=sharing).
4. **To access the database in local:**
   - Run `npx prisma studio` after ensuring the connection strings are in `.env`.

---

## Extensions

1. **Prettier Formatter _(Required)_:**
   - We will use Prettier Formatter for code and CSS formatting to make them consistent
   - In VS Code, go to Extensions → Search for "Prettier - Code Formatter".
   - Use the shortcut `Alt + Shift + F` to format the code (Please apply **every time** you finish developing any component).

2. **Code Spell Checker _(Required)_:**
   - A basic spell checker for codes and comments
   - In VS Code, go to Extensions → Search for "Code Spell Checker".

3. **Tailwind CSS IntelliSense _(Required)_:**
   - Extension for autocompleting Tailwind CSS, display CSS info by hovering, etc.
   - In VS Code, go to Extensions → Search for "Tailwind CSS IntelliSense".

3. **Color Highlight:**
   - Useful extension to color any string that is RGB hex, helpful when you need to style component using CSS
   - In VS Code, go to Extensions → Search for "Color Highlight".

4. **Custom CSS Class:**

   a. **CSS Peek**:
     - Allow you to navigate to custom CSS classes (note that CSS custom class will not display info on hover, and please refer to [CSS Section](##CSS) for more info on custom CSS classes)
     - In VS Code, go to Extensions → Search for "CSS Peek".

   b. **IntelliSense for CSS class names in HTML:**
     - Allow auto-complete custom CSS classes
     - In VS Code, go to Extensions → Search for "IntelliSense for CSS class names in HTML".

5. **AI Copilot:**
   - Some AI Copilots that are free and integrated in VS Code:
      1. Supermaven (Have inline code suggestion and understand context, can input OpenAI token for 4o model)
      2. Codeium (Have inline code suggestion and understand context)
      3. GitHub Copilot (Only chat suggestion)
   - If you need OpenAI Token, please use Khai Hung's one here [**Credentials Doc**](https://docs.google.com/spreadsheets/d/1my1Zc9_Un7eTqTuCPq15j6l3JaTWjnjFYI3dSljMqXo/edit?usp=sharing) '
   - Please DO NOT use Copilot excessively and try to understand the code completely
 
---

## React Coding for Accessibility

As part of our commitment to accessibility as a non-profit organization to promote inclusivity, please ensure that all components use WAI-ARIA standards whenever possible. Below are some resources and guidelines:

1. **WAI-ARIA Guidelines:**
   - Use WAI-ARIA attributes for accessibility in all React components if possible.
   - Usually, we don't need to apply ARIA if the content is self-explained (for example button "Login"). However, if the element cannot be understood without a context or actually seeing (a Google icon that allows login with Google, loading spinner, any icons and their functionalities, etc.), then we have to add ARIA attributes
   - The most common ARIA attribute is "aria-label", which indicates the ARIA content for the elements. There are also "aria-current" (for indicating current page), "aria-sort" (for sorting table), etc. Please learn more about them and use them accordingly.  
   - For more info and best practices, refer to the following links:
     - [ARIA Attributes Guide](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA)
     - [React Accessibility Documentation](https://legacy.reactjs.org/docs/accessibility.html)
     - [Improving Accessibility in React](https://tusharkale.medium.com/improving-accessibility-in-react-fb48b553f10f)
     - [Canadian Website Accessibility Guidelines](https://hostingcanada.org/canadian-website-accessibility-guidelines/)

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
   - Use **only ** fonts from `lib/ui/fonts`. They are Google font library suited for web development
   - There are two main fonts:
     - Header font: [Tai Heritage Pro](https://fonts.google.com/specimen/Tai+Heritage+Pro)
     - Text font: [Roboto](https://fonts.google.com/specimen/Roboto)
   - We will use them using CSS variables (Please refer to "lib/ui/css/header.css" for more info)

3. **CSS Optimization:**
   - Group related font and styling rules together in the CSS (in this folder "lib/ui/css").
   - Check for existing styles before creating new ones to avoid duplication.
![image](https://github.com/user-attachments/assets/e291e283-0238-43bf-bfc9-5b370d6303fa)
