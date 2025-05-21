---
# Stripe Integration Documentation

The current project implements Stripe payment processing across multiple features including class payments, memberships, and job registrations. Below is a detailed breakdown of the Stripe integration components and their functionalities.

## Core Components

### 1. **Type Definitions** (`lib/types/stripe.d.ts`):
   - Contains TypeScript type definitions for Stripe
   - Extends the Stripe namespace with custom interfaces
   - Defines types for Invoice and subscription metadata

### 2. **Webhook Handler** (`app/api/webhooks/stripe/route.ts`):
   - Handles all incoming Stripe webhook events
   - Processes three main event types:
     - `checkout.session.completed`
     - `payment_intent.succeeded`
     - `invoice.paid`
   - Key functionalities:
     - Validates webhook signatures
     - Processes payment data
     - Updates subscription information
     - Records payments in the database
     - Manages membership status

### 3. **Payment Components**:
   Located in `app/[locale]/(Home)/events/(Classes)/class_component_stripepayment/`:

   a. __PaymentOptions.tsx__:
   - Displays available payment options
   - Handles payment method selection

   b. __CheckoutFormTest.tsx__:
   - Test implementation of the checkout form
   - Used for development and testing purposes

   c. __ClassQuickCheckout.tsx__:
   - Implements quick checkout functionality for classes
   - Streamlined payment process for class registrations

   d. __ClassNormalCheckOut.tsx__:
   - Standard checkout implementation for classes
   - Full-featured payment form with additional options

### 4. **Registration Pages**:
   Located in `app/[locale]/(Home)/registration/`:

   a. __Jobs Registration__:
   - `jobs/page.tsx`: Main jobs registration page
   - `jobs/[jobKeyName]/page.tsx`: Individual job registration
   - `jobs/(Admin)/allJobs/page.tsx`: Admin view of all job registrations

   b. __Membership Registration__:
   - `membership/page.tsx`: Handles membership subscriptions

## Payment Flow

1. ### **Initial Payment**:
   - User selects a product/service
   - Completes checkout form
   - Payment is processed through Stripe

2. ### **Subscription Handling**:
   - For memberships, creates recurring subscriptions
   - Manages subscription metadata
   - Handles subscription renewals

3. ### **Webhook Processing**:
   - Receives payment confirmations
   - Updates database records
   - Manages user roles and permissions
   - Handles subscription status updates

## Database Integration

The system integrates with Prisma to store:
- Payment records
- User subscription information
- Payment metadata
- Transaction history

## Security Features

1. ### **Webhook Security**:
   - Signature verification
   - Secure endpoint handling
   - Error logging and monitoring

2. ### **Data Protection**:
   - Secure storage of payment information
   - Protected API routes
   - Environment variable usage for sensitive data

## Environment Variables Required

```
STRIPE_SECRET_KEY=your_stripe_secret_key
STRIPE_WEBHOOK_SECRET=your_webhook_secret
```

## Best Practices

1. ### **Error Handling**:
   - Comprehensive error logging
   - Graceful failure handling
   - User-friendly error messages

2. ### **Type Safety**:
   - TypeScript integration
   - Type definitions for all Stripe objects
   - Runtime type checking

3. ### **Code Organization**:
   - Modular component structure
   - Separation of concerns
   - Reusable payment components

## Testing

The system includes test components (`CheckoutFormTest.tsx`) for:
- Payment flow testing
- Integration testing
- Webhook testing

## Maintenance

Regular maintenance tasks include:
- Monitoring webhook events
- Checking payment records
- Verifying subscription status
- Updating Stripe API versions

---

This documentation provides a comprehensive overview of the Stripe integration in the project. For specific implementation details, refer to the individual component files and their associated documentation.
