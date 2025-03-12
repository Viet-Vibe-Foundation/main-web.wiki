# Handling Axios Response Data with Error Messages in JavaScript/TypeScript

## Table of Contents
1. [Overview](#overview)
2. [Key Lessons from the Example](#key-lessons-from-the-example)
3. [Best Practices for Handling API Errors](#best-practices-for-handling-api-errors)
    - [Catch API-Specific Errors](#catch-api-specific-errors)
    - [Differentiate Between Axios Errors and Other Errors](#differentiate-between-axios-errors-and-other-errors)
    - [Provide Meaningful User Feedback](#provide-meaningful-user-feedback)
4. [Example: Handling Axios Response Data with Error Messages](#example-handling-axios-response-data-with-error-messages)
5. [Key Takeaways from the Example](#key-takeaways-from-the-example)
---

## Overview

Handling API responses correctly is crucial in backend and frontend development. Proper error handling improves user experience, system reliability, and debugging efficiency. This guide demonstrates **how to handle Axios API responses** effectively by:

- Returning proper response data
- Catching and processing different types of errors
- Displaying meaningful error messages
- Ensuring robust backend communication in Next.js, React, or any API-driven application

---

## Key Lessons from the Example
Before diving into the code, here are some key practices and lessons you can learn from this example:

### 1. Structured Error Handling
- We check if the error is an **AxiosError** and handle specific HTTP statuses.
- We differentiate between **server-side API errors**, **client-side validation errors**, and **unexpected JavaScript errors**.
- Each type of error gets a **contextual error message** instead of a generic "Something went wrong."

### 2. Graceful User Feedback with Toast Notifications
- Users are informed when a request succeeds or fails.
- Specific error messages are displayed based on the error type (e.g., duplicate entry, failed API request, etc.).
- The UI remains **responsive and interactive**, reducing frustration.

### 3. Using Axios Response Data Effectively
- On success, we use the response data and refresh relevant parts of the app.
- On failure, we attempt to **extract meaningful error messages from the backend** instead of showing generic messages.

### 4. Logging Errors for Debugging
- We `console.log` errors for **developer debugging** without exposing unnecessary details to the end user.
- This ensures that failures are recorded and can be traced during development and production.

### 5. Handling Edge Cases
- **Network Failures:** If the server is unreachable, we provide a **fallback error message**.
- **Validation Issues:** If the backend returns a **409 Conflict**, we show a relevant message to the user.
- **Unexpected Errors:** We ensure that even **unknown errors** don't break the app.

---

## Best Practices for Handling API Errors

### Catch API-Specific Errors
When handling Axios errors, check the **HTTP response status codes** to customize responses:

| HTTP Status | Meaning | Suggested Action |
|-------------|---------|------------------|
| **200-299** | Success | Proceed normally |
| **400** | Bad Request | Validate input data |
| **401** | Unauthorized | Redirect to login |
| **403** | Forbidden | Display permission error |
| **404** | Not Found | Show a "not found" message |
| **409** | Conflict | Handle duplicate entries |
| **500** | Server Error | Retry or log issue |

### Differentiate Between Axios Errors and Other Errors
- `AxiosError` provides detailed information about **failed requests**, including `response.data`, `status`, and `headers`.
- `Error` (JavaScript standard error) handles unexpected issues, like syntax errors or undefined variables.

### Provide Meaningful User Feedback
Instead of showing: 
```
"An error occurred"
```
Show: 
```
"There is already an event with this title. Please choose a different name."
```

---

## Example: Handling Axios Response Data with Error Messages
Now that you understand the best practices, let’s walk through the example:

```tsx
import axios, { AxiosError } from 'axios'
import { useRouter } from 'next/navigation'
import { toast } from '@/hooks/use-toast'
import { z } from 'zod'

// Define a schema for validation
const EventTitleSchema = z.object({
  title: z.string().min(3, 'Event title must be at least 3 characters'),
})

// Function to handle form submission
const onSubmit = async (data: z.infer<typeof EventTitleSchema>) => {
  try {
    const response = await axios.put(`/api/events/edit/${event.id}`, data)
    
    // Success notification
    toast({
      variant: 'default',
      title: 'Success',
      description: 'Event title updated successfully',
    })

    console.log(response) // Debugging log
    setIsEditing(false)
    router.refresh() // Refresh UI after successful update

  } catch (error: unknown) {
    console.log(error) // Always log errors for debugging

    // Handle Axios-specific errors
    if (error instanceof AxiosError) {
      if (error.response?.status === 409) {
        // Handle duplicate event title error
        toast({
          variant: 'destructive',
          title: 'Duplicate Event Title',
          description: 'There is already an event with this title',
        })
      } else {
        // Generic Axios error
        toast({
          variant: 'destructive',
          title: 'Error making request to database',
          description:
            error.response?.data || 'Something went wrong. Please contact the admin',
        })
      }
    } 
    // Handle JavaScript errors
    else if (error instanceof Error) {
      toast({
        variant: 'destructive',
        title: 'Error',
        description: error?.message || 'Something went wrong. Please contact the admin.',
      })
    } 
    // Handle unexpected cases
    else {
      toast({
        variant: 'destructive',
        title: 'Error',
        description: 'Something went wrong. Please contact the admin.',
      })
    }
  }
}
```

## Key Takeaways from the Example
**1. Success Handling:**

- The axios.put() request updates event details.
- A success toast notification is displayed.
- The page refreshes upon success.

**2. Error Handling:**

- 409 Conflict: Displays an error message when a duplicate event title is submitted.
- Other API Errors: Displays the backend response error message if available.
- Generic Errors: Ensures that any unexpected failure is handled gracefully.

**3. Scalability & Maintainability:**

- The approach is modular and reusable.
- It can be easily extended to other API requests.
- Error messages are user-friendly and developer-debuggable.

