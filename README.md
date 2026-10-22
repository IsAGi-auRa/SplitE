# SplitE

<div align="center">

### Split smart. Live easy.

A full-stack expense-sharing application to track shared costs, manage group expenses, and settle up with friends.

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Visit%20SplitE-0D1117?style=for-the-badge&logo=vercel&logoColor=white)](https://splite-coral.vercel.app/)
[![Next.js](https://img.shields.io/badge/Next.js-15-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![Convex](https://img.shields.io/badge/Convex-Backend-EE342F?style=for-the-badge)](https://convex.dev/)
[![Clerk](https://img.shields.io/badge/Clerk-Authentication-6C47FF?style=for-the-badge)](https://clerk.com/)

</div>

---

## Overview

SplitE is a full-stack expense management application that simplifies sharing costs among friends, roommates, and groups. Users can record expenses, choose how costs are split, track outstanding balances, and record settlements.

The application combines a Next.js frontend with Convex for data storage and reactive queries, Clerk for authentication, and scheduled workflows for payment reminders and personalized spending insights.

## Features

- **User authentication:** Sign up and sign in using Clerk.
- **Expense tracking:** Record expenses, amounts, categories, dates, and payment details.
- **Flexible expense splitting:** Split costs equally, by percentage, or by exact amounts.
- **Group management:** Create groups and organize shared expenses among members.
- **Individual expenses:** Track expenses and balances between people.
- **Balance tracking:** See what you owe, what others owe you, and your overall balance.
- **Settlement management:** Record repayments and track settlement history.
- **Dashboard analytics:** Review total spending, monthly spending, and expense summaries.
- **AI-powered spending insights:** Generate monthly spending analysis and recommendations using Google's Gemini API.
- **Automated payment reminders:** Use scheduled workflows to send email reminders for outstanding balances.
- **Email integration:** Send application emails through Resend.
- **Responsive interface:** Navigate expense and group-management features across screen sizes.

## Tech Stack

| Category | Technologies |
|---|---|
| Frontend | Next.js, React, JavaScript |
| Styling | Tailwind CSS |
| UI Components | Radix UI, Lucide React |
| Authentication | Clerk |
| Database and reactive queries | Convex |
| Forms and validation | React Hook Form, Zod |
| Charts and analytics | Recharts |
| AI integration | Google Gemini API |
| Background workflows | Inngest |
| Email delivery | Resend |
| Date utilities | date-fns |
| Notifications | Sonner |
| Deployment | Vercel |

## How It Works

1. **Create an account:** Sign in to access your personal expense dashboard.
2. **Add people or create a group:** Organize shared expenses for trips, roommates, or other activities.
3. **Record expenses:** Enter the amount, category, payer, participants, and preferred split method.
4. **Track balances:** Review how much each person owes or is owed.
5. **Settle up:** Record repayments and review settlement history.

## Getting Started

### Prerequisites

- Node.js and npm
- A Clerk application
- A Convex project
- A Google Gemini API key for AI-generated spending insights
- A Resend account for email delivery
- An Inngest application for scheduled workflows

### 1. Clone the repository

```bash
git clone https://github.com/ISaGix-16/SplitE.git
cd SplitE
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a `.env.local` file in the project root and configure your application credentials:

```env
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
CLERK_SECRET_KEY=your_clerk_secret_key
NEXT_PUBLIC_CONVEX_URL=your_convex_deployment_url
GEMINI_API_KEY=your_gemini_api_key
RESEND_API_KEY=your_resend_api_key
```

Replace the placeholders with your own values.

**Security:** Never commit `.env.local` or expose private credentials. Variables prefixed with `NEXT_PUBLIC_` are exposed to browser-side code, so only use them for values intended to be public.

Convex authentication also requires the appropriate Clerk JWT issuer domain to be configured in the Convex deployment environment:

```env
CLERK_JWT_ISSUER_DOMAIN=your_clerk_issuer_domain
```

Configure any additional Inngest credentials required by your deployment and follow the setup instructions for each external service.

### 4. Configure Convex

Connect the application to your Convex deployment and deploy the backend functions and database schema.

```bash
npx convex dev
```

Keep the Convex development process running while developing locally. Configure the Clerk authentication provider in Convex to match your Clerk application.

### 5. Start the development server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Development Commands

Run the application locally:

```bash
npm run dev
```

Create a production build:

```bash
npm run build
```

Start the production server after building:

```bash
npm run start
```

Run ESLint:

```bash
npm run lint
```

## Deployment

SplitE is deployed on Vercel.

To deploy your own instance:

1. Import the GitHub repository into Vercel.
2. Configure the required Clerk, Convex, Gemini, and Resend environment variables.
3. Configure and deploy the Convex backend.
4. Set the appropriate Clerk JWT issuer domain in Convex.
5. Configure Inngest to serve the application's `/api/inngest` endpoint and run the scheduled workflows.
6. Add your production domain to Clerk's allowed domains and configure any other required service settings.
7. Deploy the Next.js application and verify authentication, expense operations, settlements, and email workflows.

Optional integrations, such as AI insights and scheduled emails, require their corresponding services and credentials to be configured.

## Project Structure

```text
SplitE/
├── app/
│   ├── (auth)/          # Sign-in and sign-up pages
│   ├── (main)/          # Dashboard and expense-management pages
│   ├── api/inngest/     # Inngest endpoint
│   ├── globals.css
│   ├── layout.js
│   └── page.jsx         # Landing page
├── components/          # Shared and UI components
├── convex/              # Schema, queries, mutations, and actions
├── hooks/               # Custom React hooks
├── lib/                 # Utilities and background workflows
├── middleware.js        # Route protection
├── package.json
└── README.md
```

## Links

- **Live Application:** https://splite-coral.vercel.app/
- **Source Code:** https://github.com/ISaGix-16/SplitE
- **Developer Portfolio:** https://aman-arya.vercel.app/
- **GitHub Profile:** https://github.com/ISaGix-16
- **LinkedIn:** https://www.linkedin.com/in/aman-arya-0ab02127b/

---

<div align="center">

Built to make sharing expenses simpler. 💸

</div>
