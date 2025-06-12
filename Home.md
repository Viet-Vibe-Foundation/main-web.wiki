# Viet Vibe Foundation - Main Web Project

## Introduction

Welcome to the Viet Vibe Foundation's main web project repository! This project serves as the official website for our foundation, which is made by a collaborative effort of VVF's dev team. The following instructions will guide you on how to contribute, deploy, and maintain the web project.

---

## Table of Contents

<details>
<summary> Editors/Media Guide & Other Pages </summary>

- [Media Editors Content Creators Ultimate Guide](https://github.com/Viet-Vibe-Foundation/main-web/wiki/Media-Editors-Content-Creators-Ultimate-Guide)

- [Next.js App Router Server and Client Components Intro](https://github.com/Viet-Vibe-Foundation/main-web/wiki/Next.js-Introduction-and-Guides)
</details>

<details open>
<summary>Developers Guides and Conventions</summary>

1. [Getting Started](#getting-started)
   - [Cloning the Repository](#clone-the-repository)
   - [Installation](#installation)
   - [Environment Variables](#environment-variables)
2. [Contributing to the Project](#contributing-to-the-project)
   - [Requesting Invitation](#request-invitation)
   - [Branching Strategy](#branching-strategy)
   - [Pull Request Guidelines](#pull-request)
3. [Deployment Instructions](#deployment-instructions)
   - [AWS Account](#aws-account)
   - [Vercel](#vercel)
4. [Project Folders Instructions](#project-folders-instructions)
   - [App](#app)
   - [Components](#components)
   - [Lib](#lib)
   - [Locale](#locale)
   - [Prisma](#prisma)
   - [Public](#public)
   - [Hooks](#hooks)
5. [Domain and Database Configuration](#domain-and-database-configuration)
   - [Database Schema](#database-schema)
   - [Zoho](#zoho-domain-configurations)
   - [PostgreSQL (Neon Database)](#postgresql-neon-database)
6. [Extensions](#extensions)
   - [Prettier Formatter](#prettier-formatter-required)
   - [Code Spell Checker](#code-spell-checker-required)
   - [Tailwind CSS IntelliSense](#tailwind-css-intellisense-required)
   - [Color Highlight](#color-highlight)
   - [Custom CSS Class](#custom-css-class)
   - [AI Copilot](#ai-copilot)
7. [React Coding for Accessibility](#react-coding-for-accessibility)
   - [WAI-ARIA Guidelines](#wai-aria-guidelines)
   - [Accessibility Resources](#accessibility-resources)
8. [Translation and Localization](#translation-and-localization)
   - [i18nexus for Translation Management](#i18nexus-for-translation-management)
   - [Translation Workflow](#translation-workflow)
9. [Image, Font, and CSS Optimization](#image-font-and-css-optimization)
    - [Images](#images)
    - [Fonts](#fonts)
    - [CSS](#css)
10. [API](#api)
    - [Query Endpoints](#query-endpoints)
11. [Stripe](#stripe)
    - [Stripe Documents](#stripe-documents)
12. [Notification - Error handling](#notification-and-error-handling)
    - [Notification Library](#notification-library)
    - [Sonner Usage](#sonner-usage)
    - [Error handling instructions](#error-handling-instructions)
13. [Other Sources](#other-sources)
</details>

---

## Getting Started

To get started with the Viet Vibe Foundation web project, please follow the instructions below:

 1. ### **Clone the Repository:**
   - Make sure you clone the repository from the dev branch for development.
   
 2. ### **Installation:**
   - Follow the instructions in the README file for the environment's installation steps.

 3. ### **Environment Variables:**
   - Make sure you have the necessary environment variables set up. These can be found in the [**Env Doc**](https://docs.google.com/spreadsheets/d/1HWzT14xOBQg8zwtJ3RfTpdCH8ENshvoSRAO7LeGP1IM/edit?usp=sharing) (only accessible to officers with a VVF Gmail account).

---

## Contributing to the Project

To contribute to the project, please follow these steps:

 1. ### **Request Invitation:**
   - If you are not yet a contributor, please ask Khai Hung for an invitation to the repository (through Discord dev channel or private message).

 2. ### **Branching Strategy:**
   - _**Always**_ clone the code from the dev branch to a new branch for development.
   - When your work is complete, make a pull request to the dev branch.

 3. ### **Pull Request:**
   - Make sure that all checks pass before submitting a pull request.

     <img src="https://github.com/user-attachments/assets/30f67fa3-b284-4576-a23e-268f52368cc3" width="600">

   - _**Always**_ check and test your code in the preview of at least one of the builds of Amplify and Vercel (preferably Amplify because we host our main web there).

   - Assign shiro102 as the reviewer for your pull request.

---

## Deployment Instructions

 1. ### **AWS Account:**
   - **Account:** admin.tech@vietvibe.org
   - **Password:** Available in the [**Credentials Doc**](https://docs.google.com/spreadsheets/d/1my1Zc9_Un7eTqTuCPq15j6l3JaTWjnjFYI3dSljMqXo/edit?usp=sharing).
   - The production site is automatically integrated with the GitHub dev branch and will update when changes are made.
   - **Production Site URL:** [https://www.vietvibe.org/](https://www.vietvibe.org/)
   - For production deployment and preview

 2. ### **Vercel:**
   - **Account:** admin.tech@vietvibe.org (Ask Khai Hung for verification code).
   - For preview only

---
## Project Folders Instructions

The current project has 7 main folders: app, components, lib, locales, prisma, public and hooks.

  <img src="https://github.com/user-attachments/assets/13bda48b-2aaf-4a86-8034-8e396d6936ff" width="600">

Below are the functionalities of each folder:
   1. ### **App**:
      - Contains all the routings, the layouts and the front-end components of the website.
      - For more info about how the routing works, read here: [Next.js Introduction and Guides](https://github.com/Viet-Vibe-Foundation/main-web/wiki/Next.js-Introduction-and-Guides).

   2. ### **Components**:
      - Contains all the reusable components of our website. Currently, we have 2 types: translator and ui components.

         a. __Translator__:

          - These are predefined components used for our language translation.
          - To learn more about usage, please go to [Translation and Localization](#translation-and-localization).

         b. __Ui **(Important)**__:

          - All components here are reusable UI components from the [shadcn library](https://ui.shadcn.com/), which **_should_** be utilized instead of normal HTML ones (for example, buttons, forms, inputs, etc.). 
          - For button, there are multiple variants that you can choose, please take a look at them and use by following syntax: `<Button variant="default">`.

         c. __Loading Skeleton__:

          - These are for displaying placeholder skeleton to the users before the images/text/data are loaded in our front-end.
          - They will be used in loading.tsx, which is placed on the same level as layout.tsx and page.tsx of any path.

   3. ### **Lib**:
      - Contains all the customized actions, database queries, utility functions, reusable types, reusable custom CSS classes and Zod schema (for data type validation).
      - Please take a look at all of them, especially **_ui/css_** folder to know the existing CSS class and utilize them for more organized and efficient development.
   
   4. ### **Locale**:
      - Contains all translation JSON files for different languages.
      - This will be managed by [i18 Nexus Dashboard](https://i18nexus.com/tutorials/nextjs/react-i18next) so do not change anything. For usage please refer to: [Translation and Localization](#translation-and-localization).

   5. ### **Prisma**:
      - Contains the Prisma schema of our database and the migrations.
      - If you just start cloning the project or have any problem with the database, run:

        ```
        npx prisma migrate
        ```
      - **Connection Strings:** Available in [**Env Doc**](https://docs.google.com/spreadsheets/d/1HWzT14xOBQg8zwtJ3RfTpdCH8ENshvoSRAO7LeGP1IM/edit?usp=sharing).
      - **To access the database in local:**
      - Run `npx prisma studio` after ensuring the connection strings are in `.env`.
      - `npx prisma migrate dev` to update the db, but **only** when it does not cause the database's deletion (please check carefully). When run, give a meaningful name for the migration.
      - If you know what field is missing, then manually create a migration and use `npx prisma migrate resolve --applied #name`.
      - Use `npx prisma db push` if migrate dev does not work.

   6. ### **Public**:
      - Contains all the images or icons we want our website to access locally in the hosting server.
      - _**IMPORTANT:**_ This folder will _only_ be used for small icons and logos. For normal images please use Google Drive, further instructions read here: [Image, Font, and CSS Optimization](#image-font-and-css-optimization).

   7. ### **Hooks**:
      - Contains all the custom hooks (e.g similar to useState, useEffect).
      - One _**important**_ hook is _useToast_, which can be used to display notification to users. Please utilize this hook instead of other notification functions.
   
---

## Domain and Database Configuration

### Database Schema

<img src="https://drive.google.com/thumbnail?id=11XpWec4Qyf8rZ_yPYDUcqMiRbNwOoY10&sz=w3000" width="3000">

Link to UML: [Click here](https://app.eraser.io/workspace/nOkoZHrVDCxuiehmKd4I?origin=share)
### Zoho (Domain Configurations)
1. **Account:** tech.zoho@vietvibe.org (User role).
2. **Password:** Available in [**Credentials Doc**](https://docs.google.com/spreadsheets/d/1my1Zc9_Un7eTqTuCPq15j6l3JaTWjnjFYI3dSljMqXo/edit?usp=sharing).
3. **[Admin Console](https://mailadmin.zoho.com/cpanel/home.do)** for admin-level configurations.
4. **[Mail Console](https://mail.zoho.com/)** for email receipt (we will _not use_ Zoho mail as we already have Google Workspace email).

### PostgreSQL (Neon Database)
1. **Account:** admin.tech@vietvibe.org (Login via Google).
2. **Password:** Available in [**Credentials Doc**](https://docs.google.com/spreadsheets/d/1my1Zc9_Un7eTqTuCPq15j6l3JaTWjnjFYI3dSljMqXo/edit?usp=sharing).
3. **Connection Strings:** Available in [**Env Doc**](https://docs.google.com/spreadsheets/d/1HWzT14xOBQg8zwtJ3RfTpdCH8ENshvoSRAO7LeGP1IM/edit?usp=sharing).
4. **To access the database in local:**
   - Run `npx prisma studio` after ensuring the connection strings are in `.env`.
5. To upload db changes, you can use either:
   - `npx prisma migrate dev` for most of the time, but **only** when it does not cause the database's deletion (please check carefully). When run, give a meaningful name for the migration.
   - If you know what field is missing, then manually create a migration and use `npx prisma migrate resolve --applied name`
   - Use `npx prisma db push` if migrate dev does not work 
---

## Extensions

 1. ### **Prettier Formatter _(Required)_:**
   - We will use Prettier Formatter for code and CSS formatting to make them consistent.
   - In VS Code, go to Extensions → Search for "Prettier - Code Formatter".
   - Use the shortcut `Alt + Shift + F` to format the code (Please apply **every time** you finish developing any component).

 2. ### **Code Spell Checker _(Required)_:**
   - A basic spell checker for codes and comments.
   - In VS Code, go to Extensions → Search for "Code Spell Checker".

 3. ### **Tailwind CSS IntelliSense _(Required)_:**
   - Extension for autocompleting Tailwind CSS, display CSS info by hovering, etc.
   - In VS Code, go to Extensions → Search for "Tailwind CSS IntelliSense".

 4. ### **Color Highlight:**
   - Useful extension to color any string that is RGB hex, helpful when you need to style component using CSS.
   - In VS Code, go to Extensions → Search for "Color Highlight".

 5. ### **Custom CSS Class:**

   a. **CSS Peek**:
     - Allow you to navigate to custom CSS classes (note that CSS custom class will not display info on hover, and please refer to [CSS Section](#css) for more info on custom CSS classes).
     - In VS Code, go to Extensions → Search for "CSS Peek".

   b. **IntelliSense for CSS class names in HTML:**
     - Allow auto-complete custom CSS classes.
     - In VS Code, go to Extensions → Search for "IntelliSense for CSS class names in HTML".

 6. ### **AI Copilot:**
   - Some AI Copilots that are free and integrated in VS Code:
      1. Supermaven (Have inline code suggestion and understand context, can input OpenAI token for 4o model, fast).
      2. Codeium (Have inline code suggestions and understand context, as well as component explanation and refactoring, slow). 
      3. GitHub Copilot (Only chat suggestion).
   - If you need OpenAI Token, please use Khai Hung's one here [**Credentials Doc**](https://docs.google.com/spreadsheets/d/1my1Zc9_Un7eTqTuCPq15j6l3JaTWjnjFYI3dSljMqXo/edit?usp=sharing).
   - Please DO NOT use Copilot excessively and try to understand the code completely.
 
---

## React Coding for Accessibility

As part of our commitment to accessibility as a non-profit organization to promote inclusivity, please ensure that all components use WAI-ARIA standards whenever possible. Below are some resources and guidelines:

 1. ### **WAI-ARIA Guidelines:**
   - Use WAI-ARIA attributes for accessibility in all React components if possible.
   - Usually, we don't need to apply ARIA if the content is self-explained (for example button "Login"). However, if the element cannot be understood without a context or actually seeing (a Google icon that allows login with Google, loading spinner, any icons and their functionalities, etc.), then we have to add ARIA attributes.
   - The most common ARIA attribute is "aria-label", which indicates the ARIA content for the elements. There are also "aria-current" (for indicating current page), "aria-sort" (for sorting table), etc. Please learn more about them and use them accordingly.  

 2. ### **Accessibility Resources:**
     - [ARIA Attributes Guide](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA)
     - [React Accessibility Documentation](https://legacy.reactjs.org/docs/accessibility.html)
     - [Improving Accessibility in React](https://tusharkale.medium.com/improving-accessibility-in-react-fb48b553f10f)
     - [Canadian Website Accessibility Guidelines](https://hostingcanada.org/canadian-website-accessibility-guidelines/)

---

## Translation and Localization

### i18nexus for Translation Management
**Join the Project:**
   - Request an invitation to join the **VVF-Web** project in i18nexus if you don’t have access yet.
   
### **Translation Workflow:**

   a. _Embed translations in component:_
   - For each new component, add translations by using `initTranslation` (server) or `useTranslation` (client) based on the component type.
   - Choose the correct namespaces/workspaces that the translations are located and define the translation key name. Read part b to know how to find the namespaces/workspaces (**Note**: we can specify more than one namespace/workspace).
     
     ```javascript
     const { t } = await initTranslation(locale, ['homePage', 'common'])
     ...
     <span>{t('content-copyRight')}</span>
     ```

   - Translation key name _**must follow**_ this rule: `type-component`, where type can be: header, button, description, etc. and component is the one where the translation is in. For example: `{t('button-introduction')}` is for button in the introduction part (**Note**: different workspaces/namespaces can have same name, so you have to choose the correct workspaces/namespaces).
   - Use [i18nexus app](https://app.i18nexus.com/) to centralize and manage translation strings. It provides automatic Google Translate to Vietnamese and French from English.

   b. _Create new translations:_
   - Choose correct namespace/workspace. For example, if you want to add a translation for a button in the home page, choose "homePage". If you add a new page/route, you can create a new namespace accordingly (if you don't know if you should create or not, please ask in our Discord chat).

     <img src="https://github.com/user-attachments/assets/b34bd646-d90a-42ab-b8d4-b0ca6dcc7b80" width="600">

   - Add new English strings in **"String Management"**, the key will be the translation's name we define in part a.

     <img src="https://github.com/user-attachments/assets/eceffa60-1b25-4845-a2ec-ed25300d0bb0" width="600">

   - If you are Vietnamese, please help confirm the translations in Vietnamese after you create them in **"Translator View"** (French is optional).

     <img src="https://github.com/user-attachments/assets/12379f95-cc4c-4776-a76e-1bf142dceed3" width="600">

   - Pull the changes locally using `i18nexus pull` or restart the dev server with `yarn dev`.

---

## Image, Font, and CSS Optimization

### Images
1. **Storage:**
   - All images should be stored in this [**Google Drive folder**](https://drive.google.com/drive/folders/1uIa8JaopMOugtjboigiN3frZ1AzAWauB?usp=sharing).
   - Embed images in the code using the format below, where the `xxx` is the image ID, and `sz=w1000` is the image's width which can be changed accordingly. Please note that we will limit the image size to be _**less than**_ 1000(px) to ensure our web's speed and loading time (high-res images will cause burden when rendering the web).
     
     ```
     https://drive.google.com/thumbnail?id=xxx&sz=w1000
     ```

   - To find image ID, go to the [**Google Drive folder**](https://drive.google.com/drive/folders/1uIa8JaopMOugtjboigiN3frZ1AzAWauB?usp=sharing) > right-click on image > Open in new tab. The image id will be inside the URL between "/d/" and "/view". For example: `https://drive.google.com/file/d/1RcAKxLd76W-Nuu9FdNYlxNDdEDBD6RfU/view` -> id is `1RcAKxLd76W-Nuu9FdNYlxNDdEDBD6RfU`.

     <img src="https://github.com/user-attachments/assets/0d17e259-6614-4821-ac23-e141e4a4f1cd" width="600"> 

2. **Usage:**
   - Always use `Image` tag from `next/image` which is the most optimized image tag for Next.js project.
   - Embed the image link in `src` attribute.
   - **Always** add `alt` attribute to the image for accessibility.
   - For main images that have to be in big size such as header background, you can use `priority` attribute so it can be loaded first and improve our web loading time.
   - For background images, add to the parent div's className `relative`, and use `next-background` for the image's className, which is a custom CSS class for background. More examples, please check: `app\[locale]\(Home)\_components\_introduction\Introduction.tsx`.

3. **For more info and best practices, refer to the following links:**
    - [Image and Font optimization](https://nextjs.org/learn/dashboard-app/optimizing-fonts-images)
    
### Fonts
1. **Font Usage:**
   - Use **only** fonts from `lib/ui/fonts`. They are Google font libraries suited for web development.
   - There are two main fonts:
     - Header font: [Tai Heritage Pro](https://fonts.google.com/specimen/Tai+Heritage+Pro)
     - Text font: [Roboto](https://fonts.google.com/specimen/Roboto)
   - We will use them as CSS variables (Please refer to `lib/ui/css/header.css` for more info).

2. **For more info and best practices, refer to the following links:**
    - [Image and Font optimization](https://nextjs.org/learn/dashboard-app/optimizing-fonts-images)
    - [Use Next font as CSS variable](https://stackoverflow.com/questions/76832162/next-js-fonts-and-css-vars)

### CSS
1. **CSS Optimization:**
   - Group related font and styling rules together in the CSS (in the folder `lib/ui/css`).
   - _**Double check**_ for existing styles before creating new ones to avoid duplication.

      <img src="https://github.com/user-attachments/assets/e291e283-0238-43bf-bfc9-5b370d6303fa" height="500"> 

   - If you need a new group, please message me in our Discord chat so we can discuss.

2. **Global CSS Variable and Global Tailwind CSS Class:**
   - All global CSS variables such as bg colors, text colors, etc. are stored in `lib\ui\css\globals.css` and `tailwind.config.ts`
   - In global.css, we define CSS variables that will be used in `tailwind.config.ts`

      <img src="https://github.com/user-attachments/assets/778fcdd4-5567-44a7-b9ec-684f13d96d44" height="500"> 

   - In `tailwind.config.ts`, we define global Tailwind CSS classes that can be used everywhere in our code. The syntax will be [TailwindClass]-[mainCategory]-[variant]. For example: bg-bgColor (for default variant) or text-textColor-brand or border-bgColor-brandLight

      <img src="https://github.com/user-attachments/assets/b5e35f21-4445-46ac-9015-3e4a1b02d96c" height="500"> 

   - **_DO NOT_** use custom color/RGB hex if it can be found in our Global Tailwind CSS Class. This will help our color and design more consistent.

   - CSS and Tailwind Resources:
      - [What is Tailwind @layer?](https://bloggie.io/@kinopyo/organize-your-css-in-the-tailwind-style-with-layer-directive)

---

## API

### Query Endpoints
- Always query the GET endpoint in server components in order to protect our endpoint 
- For other endpoints such as POST, PUT, etc. always protect them by checking the user login status and the role accordingly

---

## Stripe

### Stripe Documents
- Please read: [Stripe Integration Documentation](https://github.com/Viet-Vibe-Foundation/main-web/wiki/Stripe-Integration-Documentation)

---

## Notification and Error handling

### Notification Library
- We are using toast from [Sonner library](https://ui.shadcn.com/docs/components/sonner) from shadcn/ui to display notifications/errors

### Sonner Usage
- For successful messages:

     ```javascript
        const currentDateTime = getCurrentDateTime()
        toast.success('Success', {
          description: (
            <div className="flex flex-col gap-1">
              <span>{response.message}</span>
              <span style={{ color: "var(--muted-foreground)" }}>{currentDateTime}</span>
            </div>
          ),
          style: {
            color: '#22c55e' // green-500 color
          }
        })
     ```

- For unsuccessful messages:

     ```javascript
      toast.error('Error', {
        description: (
          <div className="flex flex-col gap-1">
            <span>Something went wrong</span>
            <span style={{ color: "var(--muted-foreground)" }}>{currentDateTime}</span>
          </div>
        ),
        style: {
          color: '#ef4444' // red-500 color
        }
      })
     ```
### Error handling instructions
- Return readable and easy-to-understand messages, especially when they are for the users
- Include the actual errors as well
- Add colour for user-friendly alerts (e.g., red for errors, yellow for warnings, green for success) to improve clarity and visibility in the UI
- Ensure technical errors are logged in the console or sent to a monitoring system, while users only see helpful guidance on what to do next
- Avoid exposing sensitive information or internal server details in user-facing messages

### Other sources
- [Deep Wiki](https://deepwiki.com/Viet-Vibe-Foundation/main-web) 