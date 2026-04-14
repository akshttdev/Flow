# Flow

**Your money, finally making sense.**

Flow is an AI-powered personal finance intelligence platform that goes beyond expense tracking. It analyzes your spending behavior, detects patterns, predicts your financial future, and tells you exactly what to do next.


---

## The Problem

Most personal finance tools are glorified ledgers. They show you where your money went — after it's already gone. You find out you overspent on dining in March when April begins. You don't get a warning. You don't get a recommendation. You get a pie chart.

Flow fixes this.

---

## ✨ Features

### 🔗 Connect & Track
- Link bank accounts via **Plaid** for automatic transaction import
- Manual account support for cash, wallets, and international banks
- Bulk import via **CSV, OFX, and QIF**
- Smart duplicate detection

### 🧠 AI-Powered Insights
- Automatic behavioral pattern detection across your spending
- Anomaly alerts when something looks off (unusual charge, spike in category)
- Subscription audits — finds what you're paying for but not using
- Insights ranked by financial impact, not just recency

### 📈 Predictive Forecasting
- 30, 60, and 90-day balance forecasts based on your actual spending velocity
- Recurring transaction detection with cash flow calendar
- Shortfall warnings before your account goes negative
- What-if simulator: "What if I cut my food budget by 25%?"

### 💬 Ask Anything
- Natural language AI chat with full access to your financial data
- "How much did I spend on Zomato last month?"
- "Am I on track to hit my savings goal?"
- "Where can I cut back to save ₹5,000 more?"
- Streaming responses with supporting charts when relevant

### 🎯 Goals & Budgets
- Set financial goals (emergency fund, vacation, debt payoff, custom)
- AI-generated savings plans with monthly targets
- Smart budgets that adapt suggestions from your first 30 days of spending
- Budget alerts at 50%, 80%, and 100% threshold

### 🔐 Privacy First
- Zero financial data sold — ever
- Bank credentials never stored (Plaid handles auth)
- Full GDPR compliance: export and delete your data at any time
- All sensitive tokens AES-256 encrypted at rest

---

## 🛠 Tech Stack

| Layer | Technology |
|---|---|
| Framework | [Next.js 14](https://nextjs.org) (App Router) |
| Language | TypeScript |
| Styling | [TailwindCSS](https://tailwindcss.com) + [shadcn/ui](https://ui.shadcn.com) |
| Database | PostgreSQL via [Prisma ORM](https://prisma.io) |
| Auth | [NextAuth.js v5](https://authjs.dev) |
| AI | [Anthropic Claude API](https://anthropic.com) |
| Caching | [Redis](https://upstash.com) (Upstash) |
| Bank Connectivity | [Plaid](https://plaid.com) |
| Email | [Resend](https://resend.com) + [React Email](https://react.email) |
| File Storage | [Supabase Storage](https://supabase.com/storage) |
| Charts | [Recharts](https://recharts.org) |
| State | [Zustand](https://zustand-demo.pmnd.rs) + [React Query](https://tanstack.com/query) |
| Validation | [Zod](https://zod.dev) |
| Hosting | [Vercel](https://vercel.com) |

---

## 🚀 Getting Started

### Prerequisites

Make sure you have the following installed:

- **Node.js** 18.17 or later
- **npm**, **yarn**, or **pnpm**
- **PostgreSQL** 14+ (local or hosted)
- A **Redis** instance (Upstash free tier works great)

### 1. Clone the repository

```bash
git clone https://github.com/your-username/flow.git
cd flow
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Copy the example env file and fill in your values:

```bash
cp .env.example .env.local
```

See [Environment Variables](#-environment-variables) for a full breakdown of what's needed.

### 4. Set up the database

Run Prisma migrations to create all tables:

```bash
npx prisma migrate dev --name init
```

Generate the Prisma client:

```bash
npx prisma generate
```

Optionally, seed the database with demo data:

```bash
npx prisma db seed
```

### 5. Run the development server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) and you're in.

---

## 🗂 Project Structure

The entire project lives inside a single Next.js folder — no monorepo, no separate backend service.

```
flow/
├── prisma/
│   ├── schema.prisma          # All database models
│   ├── seed.ts                # Demo data seeder
│   └── migrations/
│
├── public/                    # Static assets
│
└── src/
    ├── app/
    │   ├── (auth)/            # Login, register, onboarding
    │   ├── (app)/             # Protected app routes
    │   │   ├── dashboard/
    │   │   ├── transactions/
    │   │   ├── budgets/
    │   │   ├── accounts/
    │   │   ├── insights/
    │   │   ├── goals/
    │   │   ├── forecast/
    │   │   ├── chat/
    │   │   └── settings/
    │   └── api/               # All route handlers live here
    │       ├── auth/
    │       ├── accounts/
    │       ├── transactions/
    │       ├── budgets/
    │       ├── insights/
    │       ├── goals/
    │       ├── forecast/
    │       ├── chat/
    │       └── plaid/
    │
    ├── components/
    │   ├── ui/                # shadcn/ui primitives
    │   ├── layout/            # Sidebar, topbar, mobile nav
    │   ├── dashboard/
    │   ├── transactions/
    │   ├── budgets/
    │   ├── insights/
    │   ├── goals/
    │   ├── forecast/
    │   ├── chat/
    │   └── shared/            # Reusable across pages
    │
    ├── services/              # Business logic (called by API routes)
    │   ├── transaction.service.ts
    │   ├── insight.service.ts
    │   ├── categorization.service.ts
    │   ├── forecast.service.ts
    │   └── ...
    │
    ├── lib/                   # Client singletons (prisma, ai, redis, plaid)
    ├── hooks/                 # Custom React hooks
    ├── store/                 # Zustand state stores
    ├── types/                 # TypeScript type definitions
    ├── validations/           # Zod schemas
    ├── config/                # Constants, category definitions
    └── emails/                # React Email templates
```

---

## 🔑 Environment Variables

Create a `.env.local` file in the project root. Below is every variable the app needs:

```env
# ─── Database ────────────────────────────────────────────
DATABASE_URL="postgresql://user:password@localhost:5432/flow"

# ─── NextAuth ────────────────────────────────────────────
NEXTAUTH_URL="http://localhost:3000"
NEXTAUTH_SECRET="your-secret-here"   # Generate: openssl rand -base64 32

# ─── Google OAuth ────────────────────────────────────────
GOOGLE_CLIENT_ID="your-google-client-id"
GOOGLE_CLIENT_SECRET="your-google-client-secret"

# ─── Anthropic (AI Insights + Chat) ──────────────────────
ANTHROPIC_API_KEY="sk-ant-..."

# ─── Plaid (Bank Connectivity) ───────────────────────────
PLAID_CLIENT_ID="your-plaid-client-id"
PLAID_SECRET="your-plaid-secret"
PLAID_ENV="sandbox"                  # sandbox | development | production

# ─── Redis / Upstash (Caching + Rate Limiting) ───────────
UPSTASH_REDIS_REST_URL="https://..."
UPSTASH_REDIS_REST_TOKEN="your-token"

# ─── Resend (Email) ──────────────────────────────────────
RESEND_API_KEY="re_..."
EMAIL_FROM="Flow <hello@yourapp.com>"

# ─── Supabase (File Storage) ─────────────────────────────
SUPABASE_URL="https://your-project.supabase.co"
SUPABASE_SERVICE_ROLE_KEY="your-service-role-key"
SUPABASE_BUCKET_NAME="receipts"

# ─── App ─────────────────────────────────────────────────
NEXT_PUBLIC_APP_URL="http://localhost:3000"
ENCRYPTION_KEY="your-32-char-key"   # For encrypting Plaid tokens at rest
```

> **Never commit `.env.local` to version control.** Only commit `.env.example` with empty values.

---

## 🧪 Running Tests

```bash
# Unit tests
npm run test

# Integration tests
npm run test:integration

# End-to-end tests (Playwright)
npm run test:e2e

# Test coverage report
npm run test:coverage
```

---

## 📦 Available Scripts

```bash
npm run dev          # Start development server
npm run build        # Production build
npm run start        # Start production server
npm run lint         # Run ESLint
npm run typecheck    # Run TypeScript compiler check
npm run db:migrate   # Run Prisma migrations
npm run db:seed      # Seed database with demo data
npm run db:studio    # Open Prisma Studio
npm run db:reset     # Drop and recreate database (dev only)
npm run email:dev    # Preview email templates (React Email)
```

---

## 🗺 Roadmap

- [x] Core transaction tracking and categorization
- [x] AI insight generation engine
- [x] Budget management with real-time tracking
- [x] AI financial chat assistant
- [x] Plaid bank connectivity
- [x] Balance forecasting and cash flow calendar
- [ ] Mobile app (React Native / Expo)
- [ ] Investment portfolio tracking
- [ ] Multi-currency support
- [ ] Shared budgets (couples / families)
- [ ] Accountant export mode (CA-ready reports)
- [ ] India bank connectivity (Setu / Perfios / AA framework)

---

## 🤝 Contributing

Contributions are welcome. Here's how to get started:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature-name`
3. Commit your changes: `git commit -m 'feat: add your feature'`
4. Push to the branch: `git push origin feature/your-feature-name`
5. Open a Pull Request

Please follow the existing code style. All PRs require passing tests and lint checks before merging.

### Commit Convention

This project uses [Conventional Commits](https://www.conventionalcommits.org):

```
feat:     new feature
fix:      bug fix
docs:     documentation changes
style:    formatting, no logic change
refactor: code restructure, no feature change
test:     adding or updating tests
chore:    build process, tooling
```

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.

---

<div align="center">

Built with focus and frustration at every budgeting app that ever showed a pie chart and called it insight.

</div>