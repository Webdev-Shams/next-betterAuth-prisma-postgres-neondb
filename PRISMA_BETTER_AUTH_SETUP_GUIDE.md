# Complete Guide: Prisma + Better Auth Setup in Next.js

This guide will walk you through setting up **Prisma** as your database ORM and **Better Auth** for authentication (email/password, sessions, etc.) in a Next.js application.

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Initial Setup](#initial-setup)
3. [Installing Dependencies](#installing-dependencies)
4. [Database Configuration](#database-configuration)
5. [Prisma Setup](#prisma-setup)
6. [Better Auth Configuration](#better-auth-configuration)
7. [Creating Auth API Routes](#creating-auth-api-routes)
8. [Frontend Pages](#frontend-pages)
9. [Testing the Setup](#testing-the-setup)
10. [Common Issues & Solutions](#common-issues--solutions)

---

## Prerequisites

Before starting, make sure you have:

- **Node.js** 18+ installed
- A **PostgreSQL database** (local or cloud-based like Neon, Supabase, Railway, etc.)
- A **Next.js** project (App Router preferred)

---

## Initial Setup

### 1. Create a Next.js Project (if you don't have one)

```bash
npx create-next-app@latest my-auth-app
cd my-auth-app
```

Choose the following options:
- TypeScript: **Yes**
- ESLint: **Yes**
- Tailwind CSS: **Yes** (optional)
- App Router: **Yes** (recommended)

---

## Installing Dependencies

### 2. Install Prisma and Better Auth

```bash
# Install Prisma
npm install @prisma/client @prisma/adapter-pg pg
npm install -D prisma @types/pg

# Install Better Auth
npm install better-auth

# Install tsx for running TypeScript scripts (optional but useful)
npm install -D tsx
```

**Packages explained:**
- `@prisma/client`: Prisma's auto-generated database client
- `@prisma/adapter-pg`: PostgreSQL adapter for Prisma
- `pg`: PostgreSQL driver
- `prisma`: Prisma CLI for migrations and schema management
- `better-auth`: Authentication library with built-in session management
- `tsx`: TypeScript executor for running scripts

---

## Database Configuration

### 3. Create a `.env` File

Create a `.env` file in your project root:

```env
# PostgreSQL Database URL
DATABASE_URL="postgresql://username:password@host:port/database?sslmode=require"

# Better Auth Secret (generate a secure random string)
BETTER_AUTH_SECRET="your-super-secret-key-min-32-characters"

# App URL (for development)
NEXT_PUBLIC_APP_URL="http://localhost:3000"
```

**Important Notes:**
- Replace the `DATABASE_URL` with your actual PostgreSQL connection string
- Generate a secure `BETTER_AUTH_SECRET` using: `openssl rand -base64 32`
- For production, use environment variables from your hosting platform
- **Never commit `.env` to version control!** Make sure it's in `.gitignore`

### Example for different database providers:

**Neon:**
```
DATABASE_URL="postgresql://user:password@ep-xxx-xxx.us-east-2.aws.neon.tech/neondb?sslmode=require"
```

**Supabase:**
```
DATABASE_URL="postgresql://postgres:password@db.xxx.supabase.co:5432/postgres"
```

**Local PostgreSQL:**
```
DATABASE_URL="postgresql://postgres:password@localhost:5432/mydb"
```

---

## Prisma Setup

### 4. Initialize Prisma

```bash
npx prisma init
```

This creates:
- `prisma/schema.prisma` - Your database schema
- Updates `.env` with `DATABASE_URL`

### 5. Configure Prisma Schema

Edit `prisma/schema.prisma`:

```prisma
// This is your Prisma schema file

generator client {
  provider = "prisma-client"
  output   = "../app/generated/prisma"
}

datasource db {
  provider = "postgresql"
}

// User model - stores user information
model User {
  id            String    @id
  name          String
  email         String
  emailVerified Boolean   @default(false)
  image         String?
  createdAt     DateTime  @default(now())
  updatedAt     DateTime  @updatedAt
  sessions      Session[]
  accounts      Account[]

  @@unique([email])
  @@map("user")
}

// Session model - tracks active user sessions
model Session {
  id        String   @id
  expiresAt DateTime
  token     String
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
  ipAddress String?
  userAgent String?
  userId    String
  user      User     @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@unique([token])
  @@index([userId])
  @@map("session")
}

// Account model - stores authentication credentials
model Account {
  id                    String    @id
  accountId             String
  providerId            String
  userId                String
  user                  User      @relation(fields: [userId], references: [id], onDelete: Cascade)
  accessToken           String?
  refreshToken          String?
  idToken               String?
  accessTokenExpiresAt  DateTime?
  refreshTokenExpiresAt DateTime?
  scope                 String?
  password              String?   // Hashed password for email/password auth
  createdAt             DateTime  @default(now())
  updatedAt             DateTime  @updatedAt

  @@index([userId])
  @@map("account")
}

// Verification model - for email verification tokens, password resets, etc.
model Verification {
  id         String   @id
  identifier String
  value      String
  expiresAt  DateTime
  createdAt  DateTime @default(now())
  updatedAt  DateTime @updatedAt

  @@index([identifier])
  @@map("verification")
}
```

**Schema Explanation:**

- **User**: Core user information (name, email, etc.)
- **Session**: Tracks logged-in sessions with tokens
- **Account**: Stores authentication methods (password, OAuth tokens, etc.)
- **Verification**: For email verification and password reset tokens

The `output = "../app/generated/prisma"` line tells Prisma to generate the client in a custom location.

### 6. Create Initial Migration

```bash
npx prisma migrate dev --name init
```

This will:
- Create the database tables
- Generate the Prisma Client
- Create a migration file in `prisma/migrations/`

### 7. Generate Prisma Client

```bash
npx prisma generate
```

This generates the type-safe Prisma Client based on your schema.

---

## Prisma Client Configuration

### 8. Create Prisma Client Singleton

Create `lib/prisma.ts`:

```typescript
import { PrismaClient } from '../app/generated/prisma/client'
import { PrismaPg } from '@prisma/adapter-pg'

// Prevent multiple instances of Prisma Client in development
const globalForPrisma = global as unknown as {
  prisma: PrismaClient
}

// Create PostgreSQL adapter
const adapter = new PrismaPg({
  connectionString: process.env.DATABASE_URL,
})

// Create Prisma Client instance
const prisma = globalForPrisma.prisma || new PrismaClient({
  adapter,
})

// In development, save to global to prevent hot-reload issues
if (process.env.NODE_ENV !== 'production') {
  globalForPrisma.prisma = prisma
}

export default prisma
```

**Why this pattern?**
- Prevents multiple Prisma Client instances during hot-reload
- Uses the PostgreSQL adapter for better performance
- Singleton pattern ensures efficient database connections

---

## Better Auth Configuration

### 9. Create Auth Server Configuration

Create `lib/auth.ts`:

```typescript
import { betterAuth } from "better-auth";
import { prismaAdapter } from "better-auth/adapters/prisma";
import prisma from './prisma';

export const auth = betterAuth({
  // Database Configuration
  database: prismaAdapter(prisma, {
    provider: "postgresql",
  }),

  // Enable email/password authentication
  emailAndPassword: {
    enabled: true,
  },

  // Optional: Session configuration
  // session: {
  //   cookieCache: {
  //     enabled: true,
  //     maxAge: 5 * 60, // 5 minutes cache
  //   },
  // },

  // Optional: Customize session duration
  // session: {
  //   expiresIn: 60 * 60 * 24 * 7, // 7 days
  //   updateAge: 60 * 60 * 24, // Update session every 24 hours
  // },
});
```

**Configuration Options:**

- `database`: Connects Better Auth to your Prisma database
- `emailAndPassword`: Enables email/password login
- `session.cookieCache`: Reduces database queries by caching session data
- `session.expiresIn`: How long sessions last before expiring

### 10. Create Auth Client for Frontend

Create `lib/auth-client.ts`:

```typescript
import { createAuthClient } from "better-auth/react";

export const authClient = createAuthClient({
  // Optional: Only needed if auth is on a different domain
  // baseURL: process.env.NEXT_PUBLIC_APP_URL,
});

// Export convenient hooks and functions
export const { 
  signIn, 
  signUp, 
  signOut, 
  useSession, 
  getSession 
} = authClient;
```

**Available Methods:**

- `signIn`: Authenticate existing users
- `signUp`: Create new user accounts
- `signOut`: End user sessions
- `useSession`: React hook for accessing session data
- `getSession`: Get session data without hooks

---

## Creating Auth API Routes

### 11. Create Better Auth API Handler

Create `app/api/auth/[...all]/route.ts`:

```typescript
import { toNextJsHandler } from "better-auth/next-js";
import { auth } from "@/lib/auth";

export const { GET, POST } = toNextJsHandler(auth);
```

**What this does:**
- Creates a catch-all route handler for all auth endpoints
- Handles: `/api/auth/sign-up/email`, `/api/auth/sign-in/email`, `/api/auth/sign-out`, etc.
- Better Auth automatically manages all authentication flows

**Available Endpoints:**
- `POST /api/auth/sign-up/email` - Create new account
- `POST /api/auth/sign-in/email` - Login
- `POST /api/auth/sign-out` - Logout
- `GET /api/auth/session` - Get current session
- And more...

---

## Frontend Pages

### 12. Create Sign-Up Page

Create `app/sign-up/page.tsx`:

```typescript
"use client";

import { useState } from "react";
import { useRouter } from "next/navigation";
import { signUp } from "@/lib/auth-client";
import Link from "next/link";

export default function SignUpPage() {
  const router = useRouter();
  const [name, setName] = useState("");
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const [error, setError] = useState<string | null>(null);
  const [loading, setLoading] = useState(false);

  async function onSubmit(e: React.FormEvent) {
    e.preventDefault();
    setError(null);
    setLoading(true);

    const { data, error } = await signUp.email({
      name,
      email,
      password,
      callbackURL: "/dashboard",
    });

    setLoading(false);

    if (error) {
      if (error instanceof Error) setError(error.message);
      else setError(String(error));
      return;
    }

    // Success - redirect to dashboard
    router.push("/dashboard");
  }

  return (
    <main className="flex min-h-screen items-center justify-center bg-gray-50">
      <div className="w-full max-w-md space-y-8 rounded-lg bg-white p-8 shadow-lg">
        <div>
          <h1 className="text-3xl font-bold text-center">Create Account</h1>
          <p className="mt-2 text-center text-sm text-gray-600">
            Sign up to get started
          </p>
        </div>

        <form onSubmit={onSubmit} className="mt-8 space-y-6">
          <div className="space-y-4">
            <div>
              <label htmlFor="name" className="block text-sm font-medium text-gray-700">
                Full Name
              </label>
              <input
                id="name"
                type="text"
                value={name}
                onChange={(e) => setName(e.target.value)}
                required
                className="mt-1 block w-full rounded-md border border-gray-300 px-3 py-2 shadow-sm focus:border-blue-500 focus:ring-blue-500"
                placeholder="John Doe"
              />
            </div>

            <div>
              <label htmlFor="email" className="block text-sm font-medium text-gray-700">
                Email Address
              </label>
              <input
                id="email"
                type="email"
                value={email}
                onChange={(e) => setEmail(e.target.value)}
                required
                className="mt-1 block w-full rounded-md border border-gray-300 px-3 py-2 shadow-sm focus:border-blue-500 focus:ring-blue-500"
                placeholder="you@example.com"
              />
            </div>

            <div>
              <label htmlFor="password" className="block text-sm font-medium text-gray-700">
                Password
              </label>
              <input
                id="password"
                type="password"
                value={password}
                onChange={(e) => setPassword(e.target.value)}
                required
                minLength={8}
                className="mt-1 block w-full rounded-md border border-gray-300 px-3 py-2 shadow-sm focus:border-blue-500 focus:ring-blue-500"
                placeholder="Minimum 8 characters"
              />
            </div>
          </div>

          {error && (
            <div className="rounded-md bg-red-50 p-4">
              <p className="text-sm text-red-800">{error}</p>
            </div>
          )}

          <button
            type="submit"
            disabled={loading}
            className="w-full rounded-md bg-blue-600 px-4 py-2 text-white font-medium hover:bg-blue-700 focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2 disabled:opacity-50 disabled:cursor-not-allowed"
          >
            {loading ? "Creating account..." : "Sign Up"}
          </button>

          <p className="text-center text-sm text-gray-600">
            Already have an account?{" "}
            <Link href="/sign-in" className="font-medium text-blue-600 hover:text-blue-500">
              Sign in
            </Link>
          </p>
        </form>
      </div>
    </main>
  );
}
```

### 13. Create Sign-In Page

Create `app/sign-in/page.tsx`:

```typescript
"use client";

import { useState } from "react";
import { useRouter } from "next/navigation";
import { signIn } from "@/lib/auth-client";
import Link from "next/link";

export default function SignInPage() {
  const router = useRouter();
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const [error, setError] = useState<string | null>(null);
  const [loading, setLoading] = useState(false);

  async function onSubmit(e: React.FormEvent) {
    e.preventDefault();
    setError(null);
    setLoading(true);

    const { data, error } = await signIn.email({
      email,
      password,
      rememberMe: true,
      callbackURL: "/dashboard",
    });

    setLoading(false);

    if (error) {
      if (error instanceof Error) setError(error.message);
      else setError(String(error));
      return;
    }

    // Success - redirect to dashboard
    router.push("/dashboard");
  }

  return (
    <main className="flex min-h-screen items-center justify-center bg-gray-50">
      <div className="w-full max-w-md space-y-8 rounded-lg bg-white p-8 shadow-lg">
        <div>
          <h1 className="text-3xl font-bold text-center">Welcome Back</h1>
          <p className="mt-2 text-center text-sm text-gray-600">
            Sign in to your account
          </p>
        </div>

        <form onSubmit={onSubmit} className="mt-8 space-y-6">
          <div className="space-y-4">
            <div>
              <label htmlFor="email" className="block text-sm font-medium text-gray-700">
                Email Address
              </label>
              <input
                id="email"
                type="email"
                value={email}
                onChange={(e) => setEmail(e.target.value)}
                required
                className="mt-1 block w-full rounded-md border border-gray-300 px-3 py-2 shadow-sm focus:border-blue-500 focus:ring-blue-500"
                placeholder="you@example.com"
              />
            </div>

            <div>
              <label htmlFor="password" className="block text-sm font-medium text-gray-700">
                Password
              </label>
              <input
                id="password"
                type="password"
                value={password}
                onChange={(e) => setPassword(e.target.value)}
                required
                className="mt-1 block w-full rounded-md border border-gray-300 px-3 py-2 shadow-sm focus:border-blue-500 focus:ring-blue-500"
                placeholder="Your password"
              />
            </div>
          </div>

          {error && (
            <div className="rounded-md bg-red-50 p-4">
              <p className="text-sm text-red-800">{error}</p>
            </div>
          )}

          <button
            type="submit"
            disabled={loading}
            className="w-full rounded-md bg-blue-600 px-4 py-2 text-white font-medium hover:bg-blue-700 focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2 disabled:opacity-50 disabled:cursor-not-allowed"
          >
            {loading ? "Signing in..." : "Sign In"}
          </button>

          <p className="text-center text-sm text-gray-600">
            Don't have an account?{" "}
            <Link href="/sign-up" className="font-medium text-blue-600 hover:text-blue-500">
              Sign up
            </Link>
          </p>
        </form>
      </div>
    </main>
  );
}
```

### 14. Create Protected Dashboard Page

Create `app/dashboard/page.tsx`:

```typescript
import { auth } from "@/lib/auth";
import { headers } from "next/headers";
import { redirect } from "next/navigation";
import Link from "next/link";

export default async function DashboardPage() {
  // IMPORTANT: In Next.js 15/16, headers() must be awaited
  const session = await auth.api.getSession({
    headers: await headers(),
  });

  // Redirect to sign-in if not authenticated
  if (!session) {
    redirect("/sign-in");
  }

  return (
    // ... UI Code ...
  );
}
```

---

## Important Architectural Notes

### 1. Client vs. Server Components
- **Server Components** (default): Use these for fetching sessions (as shown in the Dashboard). They are more secure and faster for initial page loads.
- **Client Components** (`"use client"`): Use these for forms (Sign-up/Sign-in) and interactive buttons (Sign-out) where you need React hooks like `useState` or `useRouter`.

### 2. Trusted Origins
In `lib/auth.ts`, make sure to include `trustedOrigins` if you are testing on different ports (like 3001) or deploying to a custom domain:

```typescript
export const auth = betterAuth({
  // ...
  trustedOrigins: [
    "http://localhost:3000",
    "http://localhost:3001",
  ],
});
```

### 15. Create Sign-Out Component (Optional)

Create `components/SignOutButton.tsx`:

```typescript
"use client";

import { signOut } from "@/lib/auth-client";
import { useRouter } from "next/navigation";

export function SignOutButton() {
  const router = useRouter();

  async function handleSignOut() {
    await signOut();
    router.push("/sign-in");
  }

  return (
    <button
      onClick={handleSignOut}
      className="rounded-md bg-red-600 px-4 py-2 text-white font-medium hover:bg-red-700"
    >
      Sign Out
    </button>
  );
}
```

---

## Testing the Setup

### 16. Run Your Application

```bash
# Start the development server
npm run dev
```

### 17. Test the Auth Flow

1. **Navigate to Sign-Up** (`http://localhost:3000/sign-up`)
   - Create a new account with name, email, and password
   - Should redirect to `/dashboard` on success

2. **Check Dashboard** (`http://localhost:3000/dashboard`)
   - Should see welcome message with user's name
   - Should see session information
   - If not logged in, redirects to `/sign-in`

3. **Sign Out**
   - Click "Sign Out" button
   - Should redirect to sign-in page
   - Dashboard should now be inaccessible

4. **Sign In** (`http://localhost:3000/sign-in`)
   - Use the credentials you created
   - Should redirect back to `/dashboard`

### 18. Verify Database

```bash
# Open Prisma Studio to view database
npx prisma studio
```

Check that:
- User record was created in the `user` table
- Session record exists in the `session` table
- Account record with hashed password in the `account` table

---

## Common Issues & Solutions

### Issue 1: "Can't reach database server"

**Problem:** Prisma can't connect to your database.

**Solution:**
- Verify your `DATABASE_URL` in `.env` is correct
- Check if your database is running
- For cloud databases, verify IP whitelisting/firewall rules
- Test connection:
  ```bash
  npx prisma db pull
  ```

### Issue 2: "Prisma Client not found"

**Problem:** The Prisma Client hasn't been generated.

**Solution:**
```bash
npx prisma generate
```

### Issue 3: "Table doesn't exist"

**Problem:** Database migrations haven't been run.

**Solution:**
```bash
npx prisma migrate dev
```

### Issue 4: Session not persisting

**Problem:** User gets logged out on page refresh.

**Solution:**
- Make sure cookies are enabled
- Check `BETTER_AUTH_SECRET` is set in `.env`
- Verify `rememberMe: true` in sign-in call

### Issue 5: "Password must be hashed"

**Problem:** Better Auth requires password hashing (handled automatically).

**Solution:**
- Better Auth automatically hashes passwords
- Never store plain-text passwords
- Use at least 8 character minimum for passwords

### Issue 6: Can't import from generated Prisma client

**Problem:** TypeScript can't find the generated client.

**Solution:**
- Ensure `output = "../app/generated/prisma"` is in `schema.prisma`
- Run `npx prisma generate`
- Restart your TypeScript server
- Import like: `import { PrismaClient } from '../app/generated/prisma/client'`

---

## Best Practices

### Security
1. **Environment Variables**: Never commit `.env` files
2. **Password Requirements**: Enforce minimum 8 characters
3. **HTTPS**: Always use HTTPS in production
4. **Secret Keys**: Use strong, random secrets (32+ characters)
5. **Rate Limiting**: Add rate limiting to auth endpoints

### Performance
1. **Session Caching**: Enable cookie cache for fewer DB queries
2. **Connection Pooling**: Use PgBouncer for PostgreSQL in production
3. **Prisma Client**: Use singleton pattern to prevent multiple instances

### Database
1. **Migrations**: Always use migrations, never `prisma db push` in production
2. **Backups**: Regularly backup your database
3. **Indexing**: The schema includes proper indexes for performance

### Code Organization
```
app/
├── api/
│   └── auth/
│       └── [...all]/
│           └── route.ts        # Auth API handler
├── sign-in/
│   └── page.tsx                # Sign-in page
├── sign-up/
│   └── page.tsx                # Sign-up page
└── dashboard/
    └── page.tsx                # Protected route

lib/
├── auth.ts                     # Server auth config
├── auth-client.ts              # Client auth functions
└── prisma.ts                   # Prisma client singleton

prisma/
├── schema.prisma               # Database schema
└── migrations/                 # Database migrations
```

---

## Advanced Features

### Add Email Verification

Update `lib/auth.ts`:

```typescript
export const auth = betterAuth({
  database: prismaAdapter(prisma, {
    provider: "postgresql",
  }),
  emailAndPassword: {
    enabled: true,
    requireEmailVerification: true, // Enable email verification
  },
  emailVerification: {
    sendVerificationEmail: async ({ user, url }) => {
      // Send email with verification link
      // Integrate with SendGrid, Resend, or other email service
      console.log(`Verification email for ${user.email}: ${url}`);
    },
  },
});
```

### Add OAuth Providers (Google, GitHub, etc.)

```typescript
export const auth = betterAuth({
  database: prismaAdapter(prisma, {
    provider: "postgresql",
  }),
  emailAndPassword: {
    enabled: true,
  },
  socialProviders: {
    google: {
      clientId: process.env.GOOGLE_CLIENT_ID!,
      clientSecret: process.env.GOOGLE_CLIENT_SECRET!,
    },
    github: {
      clientId: process.env.GITHUB_CLIENT_ID!,
      clientSecret: process.env.GITHUB_CLIENT_SECRET!,
    },
  },
});
```

### Add Two-Factor Authentication

```typescript
export const auth = betterAuth({
  database: prismaAdapter(prisma, {
    provider: "postgresql",
  }),
  emailAndPassword: {
    enabled: true,
  },
  twoFactor: {
    enabled: true,
  },
});
```

---

## Useful Commands Reference

```bash
# Prisma Commands
npx prisma init                    # Initialize Prisma
npx prisma generate                # Generate Prisma Client
npx prisma migrate dev             # Create and apply migrations
npx prisma migrate deploy          # Apply migrations in production
npx prisma studio                  # Open database GUI
npx prisma db push                 # Push schema without migrations (dev only)
npx prisma db pull                 # Pull schema from existing database

# Development
npm run dev                        # Start dev server
npm run build                      # Build for production
npm run start                      # Start production server

# Database Reset (WARNING: Deletes all data)
npx prisma migrate reset           # Reset database and re-run all migrations
```

---

## Resources

- **Better Auth Documentation**: https://better-auth.com/docs
- **Prisma Documentation**: https://www.prisma.io/docs
- **Next.js Documentation**: https://nextjs.org/docs
- **PostgreSQL Documentation**: https://www.postgresql.org/docs/

---

## Conclusion

You now have a fully functional authentication system with:
- ✅ Email/password authentication
- ✅ Secure session management
- ✅ Database persistence with Prisma
- ✅ Protected routes
- ✅ Type-safe database queries
- ✅ Modern, production-ready setup

This setup can be easily extended with OAuth providers, email verification, two-factor authentication, and more!

---

## Next Steps

1. **Add Email Verification**: Integrate with an email service
2. **Add OAuth**: Enable Google, GitHub, or other providers
3. **Add 2FA**: Implement two-factor authentication
4. **Add Rate Limiting**: Protect against brute-force attacks
5. **Add Password Reset**: Implement forgot password flow
6. **Add User Roles**: Create admin, user, and other roles
7. **Add Profile Management**: Let users update their information

Happy coding! 🚀
