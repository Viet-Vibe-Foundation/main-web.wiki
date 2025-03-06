# Next.js App Router: Understanding Server and Client Components

## Introduction
The **Next.js App Router** introduces a new way of handling routing, rendering, and data fetching. It leverages **Server Components** by default while allowing **Client Components** when interactivity is needed. Understanding how these components work and when to use them is key to building high-performance applications.

---

## Table of Contents

1. [Server Components and Client Components in App Router](#server-components-and-client-components-in-app-router)
   - [Server Components (Default)](#server-components-default)
   - [Client Components](#client-components)
   - [How Components Render in App Router](#how-components-render-in-app-router)
   - [Pros and Cons](#pros-and-cons)
     - [Server Components](#server-components)
     - [Client Components](#client-components)
   - [Why Use Next.js App Router?](#why-use-nextjs-app-router)
   - [Best Practices](#best-practices)
   - [Use Cases](#use-cases)
2. [Routing in Next.js App Router](#routing-in-nextjs-app-router)
   - [Basic Routing](#basic-routing)
   - [Dynamic Routing](#dynamic-routing)
   - [Layouts in Next.js App Router](#layouts-in-nextjs-app-router)
     - [Example Layout Usage](#example-layout-usage)
     - [Benefits of Layouts](#benefits-of-layouts)

---

## Server Components and Client Components in App Router

### Server Components (Default)
Server Components are the default in the App Router. They run entirely on the server and return static HTML to the client, making them efficient for performance and SEO.

**Characteristics:**
- Rendered on the server before sending HTML to the browser.
- No JavaScript is sent to the client.
- Can fetch data directly from databases or APIs without exposing API keys.
- Cannot use React hooks like `useState`, `useEffect`, or `useContext`.
- Ideal for rendering static and dynamic content that does not require interactivity.

**Example:**
```tsx
const ServerComponent = async () => {
  const data = await fetch('https://api.example.com/data').then(res => res.json());

  return (
    <div>
      <h1>Data from API</h1>
      <pre>{JSON.stringify(data, null, 2)}</pre>
    </div>
  );
};

export default ServerComponent;
```

### Client Components
Client Components are explicitly defined using `'use client'`. They allow for interactivity, such as handling user input, state, and effects.

**Characteristics:**
- Rendered in the browser after hydration.
- Allows the use of React hooks (`useState`, `useEffect`, etc.).
- Required for interactive elements like buttons, forms, and modals.
- Can only fetch data via API calls from the client side.

**Example:**
```tsx
'use client';

import { useState } from 'react';

const ClientComponent = () => {
  const [count, setCount] = useState(0);

  return (
    <div>
      <h1>Counter: {count}</h1>
      <button onClick={() => setCount(count + 1)}>Increment</button>
    </div>
  );
};

export default ClientComponent;
```

## How Components Render in App Router
- **Server Components**: Render on the server and return HTML to the client, reducing JavaScript bundle size.
- **Client Components**: Render in the browser and are hydrated after the initial page load.
- **Hybrid Approach**: Next.js App Router allows Server and Client Components to be combined for performance and interactivity.

## Pros and Cons

### Server Components
✅ **Pros:**
- Faster initial page load due to reduced JavaScript bundle size.
- Improved SEO and performance.
- Direct data fetching from databases and APIs without exposing secrets.

❌ **Cons:**
- Cannot handle interactivity (requires Client Components for event handling and state management).
- Debugging can be more challenging as execution happens on the server.

### Client Components
✅ **Pros:**
- Allows interactivity using React hooks.
- Supports user-driven state changes (e.g., input fields, modals).

❌ **Cons:**
- Larger JavaScript bundle, increasing time-to-interactive.
- Requires hydration, which can slow down page performance if overused.

## Why Use Next.js App Router?
The App Router improves both performance and developer experience by offering:

- **Automatic Server Rendering**: Server Components by default for better performance.
- **Hybrid Rendering**: Ability to mix Server and Client Components where needed.
- **Better SEO**: Server-rendered pages are indexable by search engines.
- **Built-in Data Fetching**: Fetch data directly in Server Components without exposing API keys.
- **Simplified Routing**: File-based routing with powerful layouts and nested routes.

## Best Practices
- Use **Server Components** by default for optimal performance.
- Use **Client Components** only when interactivity is required.
- Minimize Client Component usage to avoid unnecessary JavaScript.
- Optimize API requests in Server Components to reduce client-side network calls.
- Leverage **loading UI states** with React Suspense for better UX.

## Use Cases

1. **Buttons:**
   - Use a `<Link>` component to wrap the button instead of using the `onClick` attribute to avoid converting it to a Client Component. This ensures the button remains a Server Component, improving performance.
     ```tsx
     import Link from 'next/link';

     const ServerButton = () => {
       return (
         <Link href="/about">
           <button>Go to About Page</button>
         </Link>
       );
     };
     ```
2. **Conditional Rendering Based on Authentication:**
   - If we need to show different UI based on authentication, instead of using `useState` and `useEffect`, use `auth()` from NextAuth or a similar server-side authentication function. For example: 

     ❌ Client Component Approach (Less Efficient):

     ```tsx
     'use client';
     import { useEffect, useState } from 'react';

     const AuthStatus = () => {
     const [isAuthenticated, setIsAuthenticated] = useState(false);

     useEffect(() => {
	 fetch('/api/auth')
         .then((res) => res.json())
         .then((data) => setIsAuthenticated(data.authenticated));
      }, []);
     return <p>{isAuthenticated ? 'Logged In' : 'Logged Out'}</p>;
     };
     ```

     ✅ Server Component Approach (More Efficient):
      ```tsx
      import { auth } from '@/lib/auth';

      const AuthStatus = async () => {
       const session = await auth();
       return <p>{session ? 'Logged In' : 'Logged Out'}</p>;
      };

     export default AuthStatus;
     ```   
---
# Routing in NextJS App Router
The App Router follows a **file-based routing system**, where folders and files inside the `app/` directory define routes.

### Basic Routing
- A file named `page.tsx` inside a folder acts as a route.
- Nested folders create nested routes.

**Example Structure:**
```
/app
  ├── page.tsx  (Homepage - `/`)
  ├── about
  │   ├── page.tsx  (About Page - `/about`)
  ├── blog
  │   ├── page.tsx  (Blog Home - `/blog`)
  │   ├── [slug]
  │   │   ├── page.tsx  (Dynamic Blog - `/blog/:slug`)
```

### Dynamic Routing
Dynamic routes are created using **square brackets**.

**Example:**
```tsx
const BlogPost = ({ params }: { params: { slug: string } }) => {
  return <h1>Blog Post: {params.slug}</h1>;
};

export default BlogPost;
```

## Layouts in Next.js App Router
The `layout.tsx` file allows you to **share UI across multiple pages**, such as headers, sidebars, or footers.

### Example Layout Usage
```tsx
const Layout = ({ children }: { children: React.ReactNode }) => {
  return (
    <div>
      <header>My App Header</header>
      <main>{children}</main>
      <footer>My App Footer</footer>
    </div>
  );
};

export default Layout;
```

### Benefits of Layouts
- Ensures consistent UI across multiple pages.
- Improves performance by persisting shared components.
- Allows nested layouts for modular designs.
