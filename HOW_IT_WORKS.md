# ClawdHost - Complete Technical Documentation

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [System Architecture](#2-system-architecture)
3. [Technology Stack](#3-technology-stack)
4. [Applications Breakdown](#4-applications-breakdown)
5. [Database Schema](#5-database-schema)
6. [API Reference](#6-api-reference)
7. [Authentication & Authorization](#7-authentication--authorization)
8. [User Flows & Workflows](#8-user-flows--workflows)
9. [Provisioning System](#9-provisioning-system)
10. [Gateway RPC Protocol](#10-gateway-rpc-protocol)
11. [Payment & Billing](#11-payment--billing)
12. [Email Communication](#12-email-communication)
13. [Analytics & Monitoring](#13-analytics--monitoring)
14. [Security Considerations](#14-security-considerations)
15. [Configuration & Environment](#15-configuration--environment)
16. [Development Guide](#16-development-guide)
17. [Deployment Infrastructure](#17-deployment-infrastructure)

---

## 1. Project Overview

### What is ClawdHost?

**ClawdHost** is a managed hosting platform for **MoltBot**, an open-source AI assistant that runs 24/7 and can be controlled via messaging platforms like Telegram, WhatsApp, and Discord. The platform eliminates the complexity of self-hosting by automatically provisioning and managing infrastructure for users.

### Core Value Proposition

- **Zero Infrastructure Management**: Users don't need to run their own servers or manage complex infrastructure
- **Bring Your Own API Keys**: Users provide their own AI API keys (Anthropic, OpenAI, Gemini) for full control over costs
- **Multi-Platform Support**: Deploy AI assistants to Telegram, WhatsApp, Discord, and more
- **Automated Provisioning**: One-click setup from payment to running bot

### Business Model

| Plan | Price | Features |
|------|-------|----------|
| **Free** | $0/month | 1 bot, Telegram only, BYOK (Bring Your Own Keys) |
| **Pro** | $20/month | Unlimited bots/channels, all integrations, BYOK |
| **Apple** | $149/month | Everything in Pro + macOS machine, iMessage, iCloud |

---

## 2. System Architecture

### Monorepo Structure

ClawdHost is organized as a **pnpm monorepo** containing 4 applications and 1 shared package:

```
clawdhost/
├── apps/
│   ├── landing/          # Public marketing website & checkout (port 3000)
│   ├── app/              # User dashboard & onboarding (port 3001)
│   ├── admin-app/        # Internal admin dashboard (port 3002)
│   └── worker/           # Backend provisioning service (Express.js)
├── packages/
│   └── shared/           # Shared TypeScript types and utilities
├── pnpm-workspace.yaml   # Workspace configuration
└── package.json          # Root package configuration
```

### High-Level Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────────┐
│                              USER BROWSER                                │
└────────────────────────────────┬────────────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                         LANDING APP (Next.js)                            │
│                                                                          │
│  • Marketing pages (/, /pricing, /faq)                                   │
│  • Stripe checkout integration                                           │
│  • Webhook handling for payments                                         │
└────────────────────────────────┬────────────────────────────────────────┘
                                 │
              ┌──────────────────┼──────────────────┐
              │                  │                  │
              ▼                  ▼                  ▼
┌─────────────────────┐ ┌───────────────┐ ┌─────────────────────┐
│    STRIPE          │ │   CLERK       │ │    MAIN APP         │
│                    │ │               │ │    (Next.js)        │
│ • Payment          │ │ • Auth        │ │                     │
│ • Subscriptions    │ │ • User mgmt   │ │ • Onboarding flow   │
│ • Webhooks         │ │ • Sessions    │ │ • API configuration │
└─────────┬──────────┘ └───────────────┘ │ • Status tracking   │
          │                               └──────────┬──────────┘
          │                                          │
          ▼                                          ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                         WORKER SERVICE (Express.js)                      │
│                                                                          │
│  • Cloudflare tunnel creation                                            │
│  • VPS provisioning (Hetzner/Scaleway)                                   │
│  • SSH configuration & MoltBot installation                              │
│  • Gateway RPC setup                                                     │
│  • Email notifications                                                   │
└────────────────────────────────┬────────────────────────────────────────┘
                                 │
              ┌──────────────────┼──────────────────┐
              │                  │                  │
              ▼                  ▼                  ▼
┌─────────────────────┐ ┌───────────────┐ ┌─────────────────────┐
│   HETZNER CLOUD    │ │  CLOUDFLARE   │ │   NEON DATABASE     │
│                    │ │               │ │                     │
│ • VPS instances    │ │ • Tunnels     │ │ • PostgreSQL        │
│ • Linux hosting    │ │ • DNS         │ │ • User data         │
│ • Singapore DC     │ │ • Security    │ │ • Instance configs  │
└────────────────────┘ └───────────────┘ └─────────────────────┘
```

### Service Communication Flow

```
┌──────────────┐      ┌──────────────┐      ┌──────────────┐
│   Landing    │─────▶│    Worker    │─────▶│   Hetzner    │
│     App      │      │   Service    │      │    Cloud     │
└──────┬───────┘      └──────┬───────┘      └──────────────┘
       │                     │
       │                     ▼
       │              ┌──────────────┐
       │              │  Cloudflare  │
       │              │   Tunnels    │
       │              └──────────────┘
       │
       ▼
┌──────────────┐      ┌──────────────┐
│   Main App   │─────▶│ Gateway RPC  │
│  Dashboard   │      │  (MoltBot)   │
└──────────────┘      └──────────────┘
```

---

## 3. Technology Stack

### Frontend Technologies

| Technology | Version | Purpose |
|------------|---------|---------|
| Next.js | 16.1.5 | React framework with App Router |
| React | 19.2.3 | UI library |
| TypeScript | 5.x | Type safety |
| Tailwind CSS | v4 | Styling |
| Radix UI | Latest | Accessible component primitives |
| Zustand | Latest | State management |
| Lucide React | Latest | Icon library |
| PostHog.js | Latest | Product analytics |

### Backend Technologies

| Technology | Version | Purpose |
|------------|---------|---------|
| Node.js | 22+ | Runtime environment |
| Express.js | Latest | HTTP server (Worker) |
| TypeScript | 5.x | Type safety |
| ssh2 | Latest | SSH client for remote configuration |
| ws | Latest | WebSocket communication |

### Cloud Services

| Service | Purpose |
|---------|---------|
| **Stripe** | Payment processing & subscriptions |
| **Clerk** | User authentication & management |
| **Neon** | Serverless PostgreSQL database |
| **Hetzner Cloud** | Linux VPS hosting |
| **Scaleway** | macOS VPS hosting (planned) |
| **Cloudflare** | Tunnel service & DNS |
| **Resend** | Email delivery |
| **PostHog** | Product analytics |
| **Google Tag Manager** | Marketing tracking |
| **Meta Pixel** | Conversion tracking |

### Package Manager & Build Tools

| Tool | Purpose |
|------|---------|
| pnpm | Package manager with workspace support |
| Turborepo | Build orchestration (implicit via pnpm) |
| ESLint | Code linting |
| Prettier | Code formatting |

---

## 4. Applications Breakdown

### 4.1 Landing App (`/apps/landing`)

The public-facing marketing website and checkout flow.

#### Pages

| Route | Purpose |
|-------|---------|
| `/` | Homepage with hero, pricing, FAQ sections |
| `/checkout` | Stripe checkout initiation |
| `/success` | Post-purchase confirmation page |
| `/privacy` | Privacy policy |
| `/terms` | Terms of service |
| `/sso-callback` | OAuth redirect handling |

#### Key Components

```typescript
// Pricing Card Component
<PricingCard
  plan="pro"
  price="$20"
  features={["Unlimited bots", "All channels", "Priority support"]}
/>

// Logo Download Component
<LogoDownload /> // For press kit/branding assets
```

#### API Endpoints

| Method | Endpoint | Purpose |
|--------|----------|---------|
| POST | `/api/checkout` | Create Stripe checkout session |
| POST | `/api/webhooks/stripe` | Handle Stripe webhooks |
| POST | `/api/waitlist` | Waitlist signup form |

---

### 4.2 Main App (`/apps/app`)

The authenticated user dashboard for onboarding and configuration.

#### Pages

| Route | Purpose |
|-------|---------|
| `/` | Root redirect to `/setup` or `/sign-in` |
| `/setup` | Main onboarding wizard |
| `/sign-in/[[...sign-in]]` | Clerk sign-in page |
| `/sign-up/[[...sign-up]]` | Clerk sign-up page |
| `/sso-callback` | OAuth callback handler |

#### Onboarding Flow (7 Steps)

```
┌─────────────────────────────────────────────────────────────────┐
│                     ONBOARDING WIZARD                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Step 1: Welcome                                                 │
│  ├── Display terms and disclaimer                                │
│  └── User accepts to continue                                    │
│                                                                  │
│  Step 2: Anthropic API Key (Required)                            │
│  ├── Input field for Claude API key                              │
│  ├── Validation: key format check                                │
│  └── Saved to database config                                    │
│                                                                  │
│  Step 3: OpenAI API Key (Optional)                               │
│  ├── Input field for GPT API key                                 │
│  ├── "Skip" option available                                     │
│  └── Saved to database config if provided                        │
│                                                                  │
│  Step 4: Gemini API Key (Optional)                               │
│  ├── Input field for Google AI key                               │
│  ├── "Skip" option available                                     │
│  └── Saved to database config if provided                        │
│                                                                  │
│  Step 5: Telegram Bot Token                                      │
│  ├── Instructions to create bot via @BotFather                   │
│  ├── Token validation via Telegram API                           │
│  └── Bot username extracted and displayed                        │
│                                                                  │
│  Step 6: Telegram Owner Username                                 │
│  ├── Pre-approve bot owner for DM access                         │
│  └── Username stored in config                                   │
│                                                                  │
│  Step 7: Provisioning                                            │
│  ├── Real-time progress indicator                                │
│  ├── Status updates via polling                                  │
│  └── Terminal URL displayed when ready                           │
│                                                                  │
│  Step 8: Complete                                                │
│  ├── Success message                                             │
│  ├── Link to Telegram bot                                        │
│  └── Link to web terminal (ttyd)                                 │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

#### State Management (Zustand)

```typescript
interface OnboardingState {
  // Current state
  step: OnboardingStep;
  instanceId: string | null;
  provisioningStatus: "idle" | "pending" | "running" | "complete" | "error";
  provisioningMessage: string;
  terminalUrl: string | null;
  telegramBotUsername: string | null;
  error: string | null;
  isLoading: boolean;

  // Actions
  setStep(step: OnboardingStep): void;
  setInstanceId(id: string): void;
  setProvisioningStatus(status: string, message?: string): void;
  setTerminalUrl(url: string): void;
  setTelegramBotUsername(username: string): void;
  setError(error: string | null): void;
  setLoading(loading: boolean): void;
  reset(): void;
}
```

#### Step Components

```
/src/components/steps/
├── WelcomeStep.tsx         # Disclaimer acceptance
├── AnthropicStep.tsx       # Claude API key input
├── OpenAIStep.tsx          # GPT API key input (optional)
├── GeminiStep.tsx          # Gemini API key input (optional)
├── TelegramStep.tsx        # Bot token configuration
├── TelegramUserStep.tsx    # Owner username
├── ProvisioningStep.tsx    # Progress tracking
└── CompleteStep.tsx        # Success page
```

---

### 4.3 Worker Service (`/apps/worker`)

The Express.js backend service responsible for all infrastructure provisioning.

#### Architecture

```
/apps/worker/src/
├── index.ts                 # Express app entry point
├── routes/
│   ├── provision.ts         # Provisioning endpoints
│   ├── deprovision.ts       # Teardown endpoints
│   └── email.ts             # Email endpoints
├── services/
│   ├── hetzner.ts           # Hetzner Cloud API client
│   ├── scaleway.ts          # Scaleway API client (stub)
│   ├── cloudflare.ts        # Cloudflare Tunnel management
│   ├── ssh.ts               # SSH connection handling
│   └── email.ts             # Resend email service
└── utils/
    ├── cloud-init.ts        # Server initialization scripts
    └── helpers.ts           # Utility functions
```

#### Endpoints

| Method | Endpoint | Purpose |
|--------|----------|---------|
| POST | `/provision` | Start server provisioning |
| GET | `/provision/health` | Health check |
| POST | `/deprovision` | Terminate server instance |
| POST | `/email/ready` | Send completion email |

#### Provisioning Workflow

```
1. Receive provision request
   └── Extract: userId, instanceId, plan, config

2. Create Cloudflare Tunnel
   ├── Generate unique tunnel name
   ├── Create tunnel via Cloudflare API
   └── Get tunnel credentials

3. Create VPS Instance (Hetzner)
   ├── Select server type (cpx22: 2vCPU, 4GB RAM)
   ├── Select datacenter (Singapore)
   ├── Generate cloud-init script
   └── Create server via Hetzner API

4. Send progress callback
   └── POST /api/provision/callback

5. Wait for server ready
   ├── Poll Hetzner API for status
   └── Timeout after 5 minutes

6. SSH Configuration
   ├── Connect to server
   ├── Create /home/clawdbot/.clawdbot/ directory
   ├── Write clawdbot.json configuration
   ├── Write .env with API keys
   ├── Create systemd service for gateway
   └── Start gateway service

7. Wait for tunnel accessible
   ├── Retry with exponential backoff
   └── Verify tunnel endpoint responds

8. Final callback
   ├── Send gateway credentials
   └── Mark provisioning complete

9. Send completion email
   └── Include terminal URL and next steps
```

---

### 4.4 Admin App (`/apps/admin-app`)

Internal dashboard for platform administration.

#### Pages

| Route | Purpose |
|-------|---------|
| `/` | Dashboard with key metrics |
| `/instances` | List all provisioned instances |
| `/users` | List all registered users |
| `/users/[id]` | User detail view |

#### Dashboard Metrics

```typescript
interface DashboardStats {
  totalUsers: number;
  totalInstances: number;
  readyInstances: number;
  errorInstances: number;
  pendingInstances: number;
}
```

---

### 4.5 Shared Package (`/packages/shared`)

Common TypeScript types and utilities shared across applications.

#### Exported Types

```typescript
// Provisioning configuration
interface ProvisioningConfig {
  userId: string;
  instanceId: string;
  plan: "free" | "pro" | "apple";
  email: string;
  auth?: {
    anthropicKey?: string;
    openaiKey?: string;
    geminiKey?: string;
  };
  channels?: {
    telegram?: {
      botToken: string;
      botUsername: string;
      ownerUsername?: string;
    };
  };
}

// Instance information
interface InstanceInfo {
  id: string;
  status: InstanceStatus;
  provider?: string;
  serverId?: string;
  serverIp?: string;
  tunnelUrl?: string;
  terminalUrl?: string;
  gatewayUrl?: string;
}

// Status types
type InstanceStatus =
  | "pending"
  | "provisioning"
  | "configuring"
  | "ready"
  | "error"
  | "terminated";

type ProvisioningStatus =
  | "idle"
  | "pending"
  | "running"
  | "complete"
  | "error";
```

---

## 5. Database Schema

### PostgreSQL (Neon)

#### Users Table

```sql
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  clerk_user_id VARCHAR(255) UNIQUE NOT NULL,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

```typescript
interface User {
  id: string;           // UUID primary key
  clerk_user_id: string; // Clerk's user ID
  created_at: Date;
}
```

#### Instances Table

```sql
CREATE TABLE instances (
  -- Primary identifiers
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,

  -- Plan information
  plan_id VARCHAR(50) NOT NULL, -- "free" | "pro" | "apple"

  -- Stripe integration
  stripe_customer_id VARCHAR(255),
  stripe_subscription_id VARCHAR(255),

  -- Status tracking
  status VARCHAR(50) DEFAULT 'pending',
  error_message TEXT,

  -- VPS information
  provider VARCHAR(50),           -- "hetzner" | "scaleway"
  server_id VARCHAR(255),
  server_ip INET,

  -- Tunnel/Access
  tunnel_id VARCHAR(255),
  tunnel_url TEXT,
  terminal_url TEXT,

  -- Configuration
  moltbot_config JSONB,
  config_updated_at TIMESTAMP WITH TIME ZONE,

  -- Gateway RPC
  gateway_url TEXT,
  gateway_token TEXT,

  -- Provisioning progress
  provisioning_status JSONB,

  -- Timestamps
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  provisioned_at TIMESTAMP WITH TIME ZONE,
  ready_at TIMESTAMP WITH TIME ZONE,
  terminated_at TIMESTAMP WITH TIME ZONE
);

-- Indexes
CREATE INDEX idx_instances_user_id ON instances(user_id);
CREATE INDEX idx_instances_status ON instances(status);
CREATE INDEX idx_instances_stripe_subscription ON instances(stripe_subscription_id);
```

```typescript
interface Instance {
  id: string;
  user_id: string;
  plan_id: "free" | "pro" | "apple";
  stripe_customer_id: string | null;
  stripe_subscription_id: string | null;
  status: InstanceStatus;
  error_message: string | null;
  provider: "hetzner" | "scaleway" | null;
  server_id: string | null;
  server_ip: string | null;
  tunnel_id: string | null;
  tunnel_url: string | null;
  terminal_url: string | null;
  moltbot_config: MoltBotConfig | null;
  config_updated_at: Date | null;
  gateway_url: string | null;
  gateway_token: string | null;
  provisioning_status: { step: string; progress: number } | null;
  created_at: Date;
  provisioned_at: Date | null;
  ready_at: Date | null;
  terminated_at: Date | null;
}
```

#### MoltBot Config Structure (JSONB)

```typescript
interface MoltBotConfig {
  // User acceptance
  disclaimerAccepted: boolean;

  // API Keys
  auth?: {
    anthropicKey?: string;   // Claude API key
    openaiKey?: string;      // GPT API key
    geminiKey?: string;      // Google AI key
  };

  // Channel configurations
  channels?: {
    telegram?: {
      botToken: string;
      botUsername: string;
      ownerUsername?: string;
      dmPolicy?: "pairing" | "allowlist";
    };
    // Future: discord, whatsapp, etc.
  };

  // Internal tracking flags
  _openaiConfigured?: boolean;
  _geminiConfigured?: boolean;
}
```

---

## 6. API Reference

### Landing App API

#### POST `/api/checkout`

Create a Stripe checkout session.

**Request:**
```typescript
{
  planId: "free" | "pro" | "apple";
  email?: string;
}
```

**Response:**
```typescript
{
  checkoutUrl: string;  // Stripe checkout URL
}
```

**Process:**
1. Create or retrieve Stripe Customer
2. Create or retrieve Stripe Product/Price
3. Create Checkout Session with metadata
4. Return checkout URL

---

#### POST `/api/webhooks/stripe`

Handle Stripe webhook events.

**Handled Events:**

| Event | Action |
|-------|--------|
| `checkout.session.completed` | Create user, instance, trigger provisioning |
| `customer.subscription.deleted` | Mark instance terminated, deprovision |

**Process for `checkout.session.completed`:**
1. Verify webhook signature
2. Extract customer and subscription data
3. Create user in database (if not exists)
4. Create instance record
5. Send welcome email
6. Trigger worker provisioning
7. Track analytics events

---

#### POST `/api/waitlist`

Add email to waitlist.

**Request:**
```typescript
{
  email: string;
}
```

**Response:**
```typescript
{
  success: boolean;
}
```

---

### Main App API

#### GET `/api/onboarding/status`

Get current onboarding step for authenticated user.

**Response:**
```typescript
{
  step: OnboardingStep;
  instanceId: string;
  terminalUrl?: string;
  telegramBotUsername?: string;
}
```

---

#### POST `/api/onboarding/disclaimer`

Accept terms and disclaimer.

**Request:**
```typescript
{
  accepted: boolean;
}
```

**Response:**
```typescript
{
  success: boolean;
  nextStep: "anthropic";
}
```

---

#### POST `/api/onboarding/anthropic`

Save Anthropic (Claude) API key.

**Request:**
```typescript
{
  apiKey: string;
}
```

**Response:**
```typescript
{
  success: boolean;
  nextStep: "openai";
}
```

---

#### POST `/api/onboarding/openai`

Save OpenAI API key (optional).

**Request:**
```typescript
{
  apiKey?: string;
  skip?: boolean;
}
```

**Response:**
```typescript
{
  success: boolean;
  nextStep: "gemini";
}
```

---

#### POST `/api/onboarding/gemini`

Save Gemini API key (optional).

**Request:**
```typescript
{
  apiKey?: string;
  skip?: boolean;
}
```

**Response:**
```typescript
{
  success: boolean;
  nextStep: "telegram";
}
```

---

#### POST `/api/onboarding/telegram`

Save Telegram bot token.

**Request:**
```typescript
{
  botToken: string;
}
```

**Response:**
```typescript
{
  success: boolean;
  botUsername: string;
  nextStep: "telegram-user";
}
```

**Validation:**
- Calls Telegram API `getMe` to verify token
- Extracts bot username from response

---

#### POST `/api/onboarding/telegram-user`

Save Telegram owner username.

**Request:**
```typescript
{
  username: string;
}
```

**Response:**
```typescript
{
  success: boolean;
  nextStep: "provisioning";
}
```

---

#### POST `/api/provision`

Start server provisioning.

**Response:**
```typescript
{
  success: boolean;
  instanceId: string;
}
```

**Process:**
1. Get user's instance
2. Update status to "provisioning"
3. Call worker service
4. Return immediately (async processing)

---

#### GET `/api/provision/status`

Poll provisioning status.

**Query Parameters:**
```
id: string  // Instance ID
```

**Response:**
```typescript
{
  status: InstanceStatus;
  provisioningStatus?: {
    step: string;
    progress: number;
  };
  terminalUrl?: string;
  error?: string;
}
```

---

#### POST `/api/provision/callback`

Worker callback for status updates.

**Headers:**
```
Authorization: Bearer {WORKER_SECRET}
```

**Request:**
```typescript
{
  instanceId: string;
  status: "progress" | "ready" | "error";
  message?: string;
  data?: {
    serverId?: string;
    serverIp?: string;
    tunnelId?: string;
    tunnelUrl?: string;
    terminalUrl?: string;
    gatewayUrl?: string;
    gatewayToken?: string;
  };
}
```

---

#### POST `/api/provision/configure`

Apply configuration via Gateway RPC.

**Request:**
```typescript
{
  instanceId: string;
}
```

**Response:**
```typescript
{
  success: boolean;
}
```

**Process:**
1. Get instance gateway credentials
2. Connect to Gateway RPC
3. Fetch current config
4. Patch with user's API keys and channels
5. Update instance status to "ready"

---

### Worker API

#### POST `/provision`

Start server provisioning (long-running).

**Headers:**
```
Authorization: Bearer {WORKER_SECRET}
```

**Request:**
```typescript
{
  userId: string;
  instanceId: string;
  plan: "free" | "pro" | "apple";
  email: string;
  callbackUrl: string;
  config?: MoltBotConfig;
}
```

**Response:**
```
202 Accepted
```

**Note:** Returns immediately; processing happens in background.

---

#### POST `/deprovision`

Terminate server instance.

**Headers:**
```
Authorization: Bearer {WORKER_SECRET}
```

**Request:**
```typescript
{
  instanceId: string;
  provider: "hetzner" | "scaleway";
  serverId: string;
  tunnelId?: string;
}
```

**Response:**
```typescript
{
  success: boolean;
}
```

---

#### POST `/email/ready`

Send completion email.

**Headers:**
```
Authorization: Bearer {WORKER_SECRET}
```

**Request:**
```typescript
{
  email: string;
  terminalUrl: string;
  telegramBotUsername?: string;
}
```

---

## 7. Authentication & Authorization

### User Authentication (Clerk)

ClawdHost uses **Clerk** for user authentication and management.

#### Configuration

```typescript
// Environment variables
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_...
CLERK_SECRET_KEY=sk_test_...
CLERK_SIGN_IN_URL=/sign-in
CLERK_SIGN_UP_URL=/sign-up
CLERK_SIGN_IN_FALLBACK_REDIRECT_URL=/setup
CLERK_SIGN_UP_FALLBACK_REDIRECT_URL=/setup
```

#### Integration Points

```typescript
// Middleware protection (middleware.ts)
import { clerkMiddleware } from "@clerk/nextjs/server";

export default clerkMiddleware();

export const config = {
  matcher: ["/((?!.+\\.[\\w]+$|_next).*)", "/", "/(api|trpc)(.*)"],
};
```

```typescript
// Server-side auth check
import { auth } from "@clerk/nextjs/server";

export async function GET() {
  const { userId } = await auth();
  if (!userId) {
    return new Response("Unauthorized", { status: 401 });
  }
  // ...
}
```

```typescript
// Client-side auth
import { useAuth } from "@clerk/nextjs";

function Component() {
  const { isSignedIn, userId } = useAuth();
  // ...
}
```

### Inter-Service Authentication

Services communicate using a shared secret.

```typescript
// Worker secret validation
const authHeader = req.headers.authorization;
const token = authHeader?.replace("Bearer ", "");

if (token !== process.env.WORKER_SECRET) {
  return res.status(401).json({ error: "Unauthorized" });
}
```

### Gateway RPC Authentication

Token-based authentication for MoltBot communication.

```typescript
// Handshake process
1. Client connects to WebSocket
2. Server sends: { event: "connect.challenge" }
3. Client sends: { method: "connect", params: { token: "..." } }
4. Server validates token
5. Server sends: { result: "hello-ok" }
```

---

## 8. User Flows & Workflows

### 8.1 New User Registration Flow

```
┌─────────────────────────────────────────────────────────────────┐
│                     USER REGISTRATION FLOW                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  1. Visit Landing Page (clawdhost.tech)                          │
│     └── View pricing and features                                │
│                                                                  │
│  2. Select Plan                                                  │
│     ├── Free: Click "Get Started"                                │
│     ├── Pro: Click "Subscribe"                                   │
│     └── Apple: Click "Subscribe"                                 │
│                                                                  │
│  3. Stripe Checkout                                              │
│     ├── Enter payment details                                    │
│     ├── Complete purchase                                        │
│     └── Redirect to /success                                     │
│                                                                  │
│  4. Webhook Processing (Background)                              │
│     ├── Create user record                                       │
│     ├── Create instance record                                   │
│     ├── Send welcome email                                       │
│     └── Trigger provisioning                                     │
│                                                                  │
│  5. Sign In (app.clawdhost.tech)                                 │
│     ├── Enter email (same as Stripe)                             │
│     └── Clerk authentication                                     │
│                                                                  │
│  6. Complete Onboarding                                          │
│     ├── Accept disclaimer                                        │
│     ├── Enter API keys                                           │
│     ├── Configure Telegram bot                                   │
│     └── Wait for provisioning                                    │
│                                                                  │
│  7. Start Using Bot                                              │
│     ├── Message bot on Telegram                                  │
│     └── Access web terminal                                      │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### 8.2 Subscription Cancellation Flow

```
1. User cancels in Stripe portal
   │
   ▼
2. Stripe webhook: customer.subscription.deleted
   │
   ▼
3. Find instance by subscription ID
   │
   ▼
4. Update instance status to "terminated"
   │
   ▼
5. Call worker to deprovision
   │
   ▼
6. Worker actions:
   ├── Delete Cloudflare tunnel
   ├── Delete Hetzner server
   └── Clean up resources
   │
   ▼
7. Update instance terminated_at timestamp
```

### 8.3 Configuration Update Flow

```
1. User updates config in dashboard
   │
   ▼
2. Frontend calls POST /api/provision/configure
   │
   ▼
3. Backend retrieves gateway credentials
   │
   ▼
4. Connect to Gateway RPC WebSocket
   │
   ▼
5. Request current config: config.get()
   │
   ▼
6. Merge with new settings
   │
   ▼
7. Patch config: config.patch(newConfig, baseHash)
   │
   ▼
8. Gateway applies changes to MoltBot
   │
   ▼
9. Return success to frontend
```

---

## 9. Provisioning System

### Overview

The provisioning system automatically creates and configures VPS instances for users. It handles:

- Cloud provider API integration (Hetzner, Scaleway)
- Cloudflare tunnel creation for secure access
- SSH-based server configuration
- Gateway RPC setup for remote management

### Provisioning Steps

```
Step 1: Initialization
├── Generate unique server name
├── Generate secure passwords (terminal, gateway)
└── Validate configuration

Step 2: Create Cloudflare Tunnel
├── Call Cloudflare API to create tunnel
├── Get tunnel credentials and token
└── Generate tunnel configuration

Step 3: Create VPS Instance
├── Select server specifications:
│   ├── Type: cpx22 (2 vCPU, 4GB RAM)
│   ├── Location: Singapore (sin)
│   └── Image: Ubuntu 22.04
├── Generate cloud-init script
└── Call Hetzner API to create server

Step 4: Wait for Server Ready
├── Poll Hetzner API for status
├── Wait for "running" status
└── Get server IP address

Step 5: SSH Configuration
├── Connect via SSH (port 22)
├── Create directory structure:
│   └── /home/clawdbot/.clawdbot/
├── Write configuration files:
│   ├── clawdbot.json
│   └── .env
├── Create systemd service:
│   └── clawdbot-gateway.service
└── Start gateway service

Step 6: Verify Tunnel Access
├── Retry with exponential backoff
├── Test tunnel endpoint response
└── Confirm accessibility

Step 7: Final Callback
├── Send gateway credentials to app
├── Update instance status
└── Mark provisioning complete

Step 8: Send Completion Email
├── Include terminal URL
├── Include Telegram bot link
└── Provide getting started guide
```

### Cloud-Init Script

The cloud-init script runs at first boot and configures the server:

```yaml
#cloud-config
package_update: true
package_upgrade: true

packages:
  - docker.io
  - docker-compose
  - curl
  - wget

write_files:
  - path: /etc/cloudflared/config.yml
    content: |
      tunnel: ${tunnelId}
      credentials-file: /etc/cloudflared/credentials.json
      ingress:
        - hostname: ${hostname}
          service: http://localhost:7681
        - service: http_status:404

  - path: /etc/cloudflared/credentials.json
    content: |
      ${tunnelCredentials}

  - path: /etc/systemd/system/cloudflared.service
    content: |
      [Unit]
      Description=Cloudflare Tunnel
      After=network.target

      [Service]
      Type=simple
      ExecStart=/usr/local/bin/cloudflared tunnel run
      Restart=always

      [Install]
      WantedBy=multi-user.target

  - path: /etc/systemd/system/ttyd.service
    content: |
      [Unit]
      Description=Terminal over HTTP
      After=network.target

      [Service]
      Type=simple
      ExecStart=/usr/local/bin/ttyd -c ${user}:${password} bash
      Restart=always

      [Install]
      WantedBy=multi-user.target

runcmd:
  # Install cloudflared
  - curl -L https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64 -o /usr/local/bin/cloudflared
  - chmod +x /usr/local/bin/cloudflared

  # Install ttyd
  - curl -L https://github.com/tsl0922/ttyd/releases/latest/download/ttyd.x86_64 -o /usr/local/bin/ttyd
  - chmod +x /usr/local/bin/ttyd

  # Create clawdbot user
  - useradd -m -s /bin/bash clawdbot

  # Start services
  - systemctl daemon-reload
  - systemctl enable cloudflared ttyd
  - systemctl start cloudflared ttyd
```

### Server Specifications by Plan

| Plan | Provider | Server Type | Specs | Location |
|------|----------|-------------|-------|----------|
| Free | Hetzner | cpx22 | 2 vCPU, 4GB RAM | Singapore |
| Pro | Hetzner | cpx22 | 2 vCPU, 4GB RAM | Singapore |
| Apple | Scaleway | M1 | Apple Silicon | Paris (planned) |

### Error Handling

```typescript
// Retry configuration
const RETRY_CONFIG = {
  maxAttempts: 6,
  baseDelay: 5000,
  maxDelay: 15000,
  backoffFactor: 1.5,
};

// Retry with exponential backoff
async function withRetry<T>(
  fn: () => Promise<T>,
  config = RETRY_CONFIG
): Promise<T> {
  let lastError: Error;
  for (let attempt = 0; attempt < config.maxAttempts; attempt++) {
    try {
      return await fn();
    } catch (error) {
      lastError = error;
      const delay = Math.min(
        config.baseDelay * Math.pow(config.backoffFactor, attempt),
        config.maxDelay
      );
      await sleep(delay);
    }
  }
  throw lastError;
}
```

---

## 10. Gateway RPC Protocol

### Overview

The Gateway RPC protocol enables remote configuration of running MoltBot instances without requiring SSH access. It uses WebSocket for real-time bidirectional communication.

### Connection Handshake

```
Client                          Gateway
   │                               │
   │──────── WebSocket Connect ───▶│
   │                               │
   │◀─── { event: "connect.      ─│
   │       challenge" }            │
   │                               │
   │──── { method: "connect",  ───▶│
   │       params: { token } }     │
   │                               │
   │◀─── { result: "hello-ok" } ──│
   │                               │
   │      Connection Established   │
   │                               │
```

### Message Format

**Request:**
```typescript
interface RpcRequest {
  id: string;           // Unique request ID
  method: string;       // RPC method name
  params?: unknown;     // Method parameters
}
```

**Response:**
```typescript
interface RpcResponse {
  id: string;           // Matching request ID
  result?: unknown;     // Success result
  error?: {
    code: number;
    message: string;
  };
}
```

**Event (Server-initiated):**
```typescript
interface RpcEvent {
  event: string;        // Event name
  data?: unknown;       // Event data
}
```

### Available RPC Methods

#### `config.get()`

Retrieve current MoltBot configuration.

**Request:**
```typescript
{ method: "config.get", params: {} }
```

**Response:**
```typescript
{
  result: {
    config: {
      // Full MoltBot configuration
    },
    hash: "abc123..."  // Config hash for optimistic locking
  }
}
```

#### `config.patch(raw, baseHash)`

Update MoltBot configuration with optimistic locking.

**Request:**
```typescript
{
  method: "config.patch",
  params: {
    raw: {
      // Partial config to merge
      auth: {
        anthropicKey: "sk-ant-..."
      }
    },
    baseHash: "abc123..."  // Hash from config.get()
  }
}
```

**Response:**
```typescript
{
  result: {
    success: true,
    newHash: "def456..."
  }
}

// Or on conflict:
{
  error: {
    code: 409,
    message: "Config changed, please retry"
  }
}
```

### Client Implementation

```typescript
class GatewayRpcClient {
  private ws: WebSocket;
  private pendingRequests: Map<string, { resolve, reject }>;

  async connect(url: string, token: string): Promise<void> {
    this.ws = new WebSocket(url);

    return new Promise((resolve, reject) => {
      this.ws.on("message", (data) => {
        const msg = JSON.parse(data);

        if (msg.event === "connect.challenge") {
          // Respond to challenge
          this.send({
            method: "connect",
            params: { token }
          });
        } else if (msg.result === "hello-ok") {
          resolve();
        } else if (msg.id) {
          // Handle response
          const pending = this.pendingRequests.get(msg.id);
          if (pending) {
            if (msg.error) {
              pending.reject(new Error(msg.error.message));
            } else {
              pending.resolve(msg.result);
            }
            this.pendingRequests.delete(msg.id);
          }
        }
      });
    });
  }

  async call(method: string, params?: unknown): Promise<unknown> {
    const id = crypto.randomUUID();

    return new Promise((resolve, reject) => {
      this.pendingRequests.set(id, { resolve, reject });
      this.ws.send(JSON.stringify({ id, method, params }));

      // Timeout after 30 seconds
      setTimeout(() => {
        if (this.pendingRequests.has(id)) {
          this.pendingRequests.delete(id);
          reject(new Error("Request timeout"));
        }
      }, 30000);
    });
  }
}
```

### Usage in Application

```typescript
// Configure instance via Gateway RPC
async function configureInstance(instanceId: string): Promise<void> {
  const instance = await getInstanceById(instanceId);

  const client = new GatewayRpcClient();
  await client.connect(instance.gateway_url, instance.gateway_token);

  // Get current config
  const { config, hash } = await client.call("config.get");

  // Merge with user's settings
  const newConfig = {
    ...config,
    auth: instance.moltbot_config.auth,
    channels: instance.moltbot_config.channels,
  };

  // Apply changes
  await client.call("config.patch", {
    raw: newConfig,
    baseHash: hash,
  });

  client.close();
}
```

---

## 11. Payment & Billing

### Stripe Integration

ClawdHost uses Stripe for payment processing and subscription management.

### Products and Pricing

```typescript
const PLANS = {
  free: {
    name: "Free",
    price: 0,
    interval: "month",
    features: ["1 bot", "Telegram only", "Bring your own AI keys"],
  },
  pro: {
    name: "Pro",
    price: 2000, // cents
    interval: "month",
    features: ["Unlimited bots", "All channels", "Priority support"],
  },
  apple: {
    name: "Apple",
    price: 14900, // cents
    interval: "month",
    features: ["Everything in Pro", "macOS machine", "iMessage", "iCloud"],
  },
};
```

### Checkout Flow

```typescript
// Create checkout session
async function createCheckoutSession(planId: string, email: string) {
  // Get or create customer
  let customer = await stripe.customers.list({ email, limit: 1 });
  if (customer.data.length === 0) {
    customer = await stripe.customers.create({ email });
  }

  // Get or create product
  let product = await stripe.products.list({
    active: true,
    limit: 100,
  });
  product = product.data.find(p => p.metadata.planId === planId);

  if (!product) {
    product = await stripe.products.create({
      name: PLANS[planId].name,
      metadata: { planId },
    });
  }

  // Get or create price
  let price = await stripe.prices.list({
    product: product.id,
    active: true,
  });

  if (price.data.length === 0) {
    price = await stripe.prices.create({
      product: product.id,
      unit_amount: PLANS[planId].price,
      currency: "usd",
      recurring: { interval: PLANS[planId].interval },
    });
  }

  // Create checkout session
  const session = await stripe.checkout.sessions.create({
    customer: customer.id,
    mode: "subscription",
    line_items: [{ price: price.id, quantity: 1 }],
    success_url: `${baseUrl}/success?session_id={CHECKOUT_SESSION_ID}`,
    cancel_url: `${baseUrl}`,
    metadata: {
      planId,
      userId: null, // Set after Clerk auth
    },
  });

  return session.url;
}
```

### Webhook Handling

```typescript
// Webhook handler
async function handleStripeWebhook(req: Request) {
  const signature = req.headers["stripe-signature"];
  const event = stripe.webhooks.constructEvent(
    await req.text(),
    signature,
    process.env.STRIPE_WEBHOOK_SECRET
  );

  switch (event.type) {
    case "checkout.session.completed":
      await handleCheckoutComplete(event.data.object);
      break;

    case "customer.subscription.deleted":
      await handleSubscriptionCanceled(event.data.object);
      break;
  }
}

async function handleCheckoutComplete(session: Stripe.Checkout.Session) {
  const { customer, subscription, metadata } = session;

  // Create user (if not exists)
  const user = await findOrCreateUser(session.customer_details.email);

  // Create instance
  const instance = await createInstance({
    userId: user.id,
    planId: metadata.planId,
    stripeCustomerId: customer,
    stripeSubscriptionId: subscription,
    status: "pending",
  });

  // Send welcome email
  await sendWelcomeEmail(session.customer_details.email);

  // Trigger provisioning
  await triggerProvisioning(instance.id);
}

async function handleSubscriptionCanceled(subscription: Stripe.Subscription) {
  const instance = await findInstanceBySubscription(subscription.id);

  if (instance) {
    // Update status
    await updateInstance(instance.id, {
      status: "terminated",
      terminatedAt: new Date(),
    });

    // Deprovision resources
    await deprovisionInstance(instance);
  }
}
```

### Subscription Metadata

Stripe subscription metadata stores instance information:

```typescript
{
  instanceId: "uuid",
  planId: "pro",
  userId: "clerk_user_id",
}
```

---

## 12. Email Communication

### Resend Integration

ClawdHost uses Resend for transactional email delivery.

### Email Templates

#### Welcome Email

```typescript
await resend.emails.send({
  from: "ClawdHost <noreply@clawdhost.tech>",
  to: userEmail,
  bcc: ["kevin@clawdhost.tech"],
  subject: "Welcome to ClawdHost!",
  html: `
    <div style="font-family: sans-serif; max-width: 600px; margin: 0 auto;">
      <img src="https://clawdhost.tech/logo.png" alt="ClawdHost" width="150" />

      <h1>Welcome to ClawdHost!</h1>

      <p>Thank you for signing up. We're setting up your MoltBot instance now.</p>

      <p>Here's what happens next:</p>
      <ol>
        <li>Complete the onboarding wizard</li>
        <li>Add your AI API keys</li>
        <li>Configure your Telegram bot</li>
        <li>Start chatting!</li>
      </ol>

      <a href="https://app.clawdhost.tech/setup"
         style="display: inline-block; padding: 12px 24px;
                background: #4F46E5; color: white;
                text-decoration: none; border-radius: 6px;">
        Complete Setup
      </a>

      <p>If you have any questions, reply to this email.</p>

      <p>— The ClawdHost Team</p>
    </div>
  `,
});
```

#### MoltBot Ready Email

```typescript
await resend.emails.send({
  from: "ClawdHost <noreply@clawdhost.tech>",
  to: userEmail,
  bcc: ["kevin@clawdhost.tech"],
  subject: "Your MoltBot is Ready!",
  html: `
    <div style="font-family: sans-serif; max-width: 600px; margin: 0 auto;">
      <img src="https://clawdhost.tech/logo.png" alt="ClawdHost" width="150" />

      <h1>Your MoltBot is Ready!</h1>

      <p>Great news! Your AI assistant is now running and ready to chat.</p>

      <h2>Quick Links</h2>

      <p>
        <a href="https://t.me/${telegramBotUsername}">
          Chat with your bot on Telegram
        </a>
      </p>

      <p>
        <a href="${terminalUrl}">
          Access your server terminal
        </a>
      </p>

      <h2>What's Next?</h2>
      <ul>
        <li>Send a message to your bot to start chatting</li>
        <li>Customize your bot's personality and behavior</li>
        <li>Invite friends to chat with your AI</li>
      </ul>

      <p>Enjoy!</p>

      <p>— The ClawdHost Team</p>
    </div>
  `,
});
```

#### Error Notification (Admin Only)

```typescript
await resend.emails.send({
  from: "ClawdHost <alerts@clawdhost.tech>",
  to: ["kevin@clawdhost.tech", "kevin.lourd@gmail.com"],
  subject: `[ALERT] Provisioning Failed: ${instanceId}`,
  html: `
    <div style="font-family: monospace;">
      <h1>Provisioning Failed</h1>

      <p><strong>Instance:</strong> ${instanceId}</p>
      <p><strong>User:</strong> ${userEmail}</p>
      <p><strong>Plan:</strong> ${planId}</p>
      <p><strong>Error:</strong></p>
      <pre>${errorMessage}</pre>

      <p><strong>Stack Trace:</strong></p>
      <pre>${stackTrace}</pre>
    </div>
  `,
});
```

---

## 13. Analytics & Monitoring

### PostHog Integration

ClawdHost uses PostHog for product analytics.

#### Frontend Tracking

```typescript
// Initialize PostHog
import posthog from "posthog-js";

posthog.init(process.env.NEXT_PUBLIC_POSTHOG_API_KEY, {
  api_host: process.env.NEXT_PUBLIC_POSTHOG_HOST,
  loaded: (posthog) => {
    if (process.env.NODE_ENV === "development") {
      posthog.debug();
    }
  },
});

// Track events
posthog.capture("onboarding_step_reached", {
  step: "anthropic",
  instanceId: "...",
});

posthog.capture("provisioning_started", {
  instanceId: "...",
  plan: "pro",
});

posthog.capture("provisioning_complete", {
  instanceId: "...",
  duration_seconds: 120,
});
```

#### Backend Tracking

```typescript
import { PostHog } from "posthog-node";

const posthog = new PostHog(process.env.POSTHOG_API_KEY, {
  host: process.env.POSTHOG_HOST,
});

// Track server-side events
posthog.capture({
  distinctId: userId,
  event: "server_created",
  properties: {
    instanceId: "...",
    provider: "hetzner",
    plan: "pro",
  },
});

// Identify users
posthog.identify({
  distinctId: userId,
  properties: {
    email: userEmail,
    plan: planId,
    createdAt: new Date().toISOString(),
  },
});
```

### Tracked Events

| Event | Properties | Description |
|-------|------------|-------------|
| `signup_completed` | email, plan | User completes signup |
| `onboarding_step_reached` | step, instanceId | User reaches onboarding step |
| `api_key_submitted` | provider, instanceId | User submits API key |
| `provisioning_started` | instanceId, plan | Provisioning begins |
| `provisioning_progress` | instanceId, step, progress | Progress update |
| `provisioning_complete` | instanceId, duration | Provisioning succeeds |
| `provisioning_error` | instanceId, error | Provisioning fails |
| `config_updated` | instanceId | Configuration changed |
| `subscription_canceled` | instanceId, plan | User cancels |

### Google Tag Manager

Landing page includes GTM for marketing analytics:

```html
<!-- Google Tag Manager -->
<script>
  (function(w,d,s,l,i){w[l]=w[l]||[];w[l].push({'gtm.start':
  new Date().getTime(),event:'gtm.js'});var f=d.getElementsByTagName(s)[0],
  j=d.createElement(s),dl=l!='dataLayer'?'&l='+l:'';j.async=true;j.src=
  'https://www.googletagmanager.com/gtm.js?id='+i+dl;f.parentNode.insertBefore(j,f);
  })(window,document,'script','dataLayer','GTM-MFBQ79QV');
</script>
```

### Meta Pixel

Conversion tracking for Facebook/Instagram ads:

```typescript
// Track purchase event
await fetch(
  `https://graph.facebook.com/v18.0/${PIXEL_ID}/events`,
  {
    method: "POST",
    body: JSON.stringify({
      data: [{
        event_name: "Purchase",
        event_time: Math.floor(Date.now() / 1000),
        user_data: {
          em: hashEmail(userEmail),
        },
        custom_data: {
          currency: "USD",
          value: planPrice,
        },
      }],
      access_token: FACEBOOK_ACCESS_TOKEN,
    }),
  }
);
```

---

## 14. Security Considerations

### API Key Storage

- **Encryption**: API keys stored in PostgreSQL JSONB are protected by database encryption at rest
- **Transmission**: All API communication uses HTTPS/TLS
- **Logging**: API keys are never logged (redacted in log output)
- **Access**: Keys only used by MoltBot on isolated server instances

### Secrets Management

| Secret | Purpose | Storage |
|--------|---------|---------|
| `WORKER_SECRET` | Inter-service authentication | Environment variable |
| `STRIPE_WEBHOOK_SECRET` | Webhook signature validation | Environment variable |
| `CLERK_SECRET_KEY` | Backend Clerk operations | Environment variable |
| `HETZNER_API_TOKEN` | VPS provisioning | Environment variable |
| `CLOUDFLARE_API_TOKEN` | Tunnel management | Environment variable |
| `RESEND_API_KEY` | Email delivery | Environment variable |
| Gateway tokens | RPC authentication | Database (per instance) |

### Network Security

```
┌────────────────────────────────────────────────────────────────┐
│                    SECURITY ARCHITECTURE                        │
├────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Internet                                                       │
│     │                                                           │
│     ▼                                                           │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │              CLOUDFLARE (Edge Security)                  │   │
│  │  • DDoS protection                                       │   │
│  │  • WAF rules                                             │   │
│  │  • SSL termination                                       │   │
│  └─────────────────────────────────────────────────────────┘   │
│     │                                                           │
│     ▼                                                           │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │              CLOUDFLARE TUNNEL                           │   │
│  │  • Encrypted tunnel to VPS                               │   │
│  │  • No exposed public IP                                  │   │
│  │  • No inbound firewall rules needed                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│     │                                                           │
│     ▼                                                           │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │              VPS INSTANCE                                │   │
│  │  • ttyd with basic auth                                  │   │
│  │  • Gateway RPC with token auth                           │   │
│  │  • Isolated user environment                             │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└────────────────────────────────────────────────────────────────┘
```

### Authentication Layers

1. **Clerk (User Auth)**
   - JWT tokens in HTTP-only cookies
   - Server-side token validation
   - OAuth 2.0 for social login
   - Session management

2. **Inter-Service Auth**
   - Shared secret validation
   - Bearer token in Authorization header

3. **Gateway RPC Auth**
   - Unique token per instance
   - Challenge-response handshake
   - WebSocket over TLS

4. **Terminal Access (ttyd)**
   - Basic HTTP authentication
   - Random generated password per instance
   - Cloudflare tunnel encryption

### Data Protection

- **Database**: Neon PostgreSQL with encryption at rest
- **Backups**: Automatic Neon backups
- **PII**: Minimal data collection (email, API keys)
- **Retention**: Data retained until account deletion
- **GDPR**: User can request data export/deletion

---

## 15. Configuration & Environment

### Landing App Environment

```bash
# .env.local

# Stripe
STRIPE_SECRET_KEY=sk_live_...
STRIPE_WEBHOOK_SECRET=whsec_...

# Email
RESEND_API_KEY=re_...

# Meta Ads
FACEBOOK_PIXEL_ID=...
FACEBOOK_ACCESS_TOKEN=...

# Worker
WORKER_URL=https://worker.clawdhost.tech
WORKER_SECRET=your-secure-secret

# Public
NEXT_PUBLIC_BASE_URL=https://clawdhost.tech
NEXT_PUBLIC_POSTHOG_API_KEY=phc_...
NEXT_PUBLIC_POSTHOG_HOST=https://eu.i.posthog.com
```

### Main App Environment

```bash
# .env.local

# Database
DATABASE_URL=postgresql://user:pass@host/db?sslmode=require

# Clerk
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_live_...
CLERK_SECRET_KEY=sk_live_...
CLERK_SIGN_IN_URL=/sign-in
CLERK_SIGN_UP_URL=/sign-up
CLERK_SIGN_IN_FALLBACK_REDIRECT_URL=/setup
CLERK_SIGN_UP_FALLBACK_REDIRECT_URL=/setup

# Worker
WORKER_URL=https://worker.clawdhost.tech
WORKER_SECRET=your-secure-secret

# Public
NEXT_PUBLIC_APP_URL=https://app.clawdhost.tech
NEXT_PUBLIC_LOGO_DEV_TOKEN=pk_...
NEXT_PUBLIC_POSTHOG_API_KEY=phc_...
NEXT_PUBLIC_POSTHOG_HOST=https://eu.i.posthog.com
```

### Worker Environment

```bash
# .env

# Cloud Providers
HETZNER_API_TOKEN=...

# Cloudflare
CLOUDFLARE_API_TOKEN=...
CLOUDFLARE_ACCOUNT_ID=...
CLOUDFLARE_ZONE_ID=...

# Email
RESEND_API_KEY=re_...

# Auth
WORKER_SECRET=your-secure-secret

# Stripe
STRIPE_SECRET_KEY=sk_live_...

# Analytics
POSTHOG_API_KEY=phc_...
POSTHOG_HOST=https://eu.i.posthog.com
```

### Admin App Environment

```bash
# .env.local

# Database
DATABASE_URL=postgresql://user:pass@host/db?sslmode=require

# Clerk
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_live_...
CLERK_SECRET_KEY=sk_live_...
```

---

## 16. Development Guide

### Prerequisites

- Node.js 22+
- pnpm 8+
- PostgreSQL (or Neon account)
- Stripe account (test mode)
- Clerk account
- Hetzner account (for provisioning tests)
- Cloudflare account

### Initial Setup

```bash
# Clone repository
git clone https://github.com/your-org/clawdhost.git
cd clawdhost

# Install dependencies
pnpm install

# Copy environment files
cp apps/landing/.env.example apps/landing/.env.local
cp apps/app/.env.example apps/app/.env.local
cp apps/worker/.env.example apps/worker/.env
cp apps/admin-app/.env.example apps/admin-app/.env.local

# Edit environment files with your credentials
```

### Running Locally

```bash
# Run all apps
pnpm dev

# Run specific apps
pnpm dev:landing    # Landing app on port 3000
pnpm dev:app        # Main app on port 3001
pnpm dev:admin      # Admin app on port 3002
pnpm dev:worker     # Worker on port 3003
```

### Database Setup

```bash
# Run migrations (if using Prisma)
pnpm db:migrate

# Or execute SQL directly
psql $DATABASE_URL < schema.sql
```

### Testing Stripe Webhooks

```bash
# Install Stripe CLI
brew install stripe/stripe-cli/stripe

# Login
stripe login

# Forward webhooks to local
stripe listen --forward-to localhost:3000/api/webhooks/stripe
```

### Code Structure Conventions

```
src/
├── app/                    # Next.js App Router pages
│   ├── api/               # API routes
│   ├── (auth)/            # Auth-required routes
│   └── page.tsx           # Page components
├── components/            # React components
│   ├── ui/               # Generic UI components
│   └── steps/            # Onboarding step components
├── lib/                   # Utilities and services
│   ├── db.ts             # Database operations
│   ├── stripe.ts         # Stripe utilities
│   └── utils.ts          # General utilities
├── store/                 # Zustand stores
└── types/                 # TypeScript types
```

### Commit Conventions

```
feat: Add new feature
fix: Bug fix
docs: Documentation changes
refactor: Code refactoring
test: Add or update tests
chore: Maintenance tasks
```

---

## 17. Deployment Infrastructure

### Production Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    PRODUCTION DEPLOYMENT                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌──────────────────┐  ┌──────────────────┐                     │
│  │   VERCEL         │  │   VERCEL         │                     │
│  │   Landing App    │  │   Main App       │                     │
│  │   clawdhost.tech │  │   app.clawdhost  │                     │
│  └──────────────────┘  └──────────────────┘                     │
│                                                                  │
│  ┌──────────────────┐  ┌──────────────────┐                     │
│  │   VERCEL         │  │   RAILWAY        │                     │
│  │   Admin App      │  │   Worker         │                     │
│  │   admin.clawd... │  │   worker.clawd   │                     │
│  └──────────────────┘  └──────────────────┘                     │
│                                                                  │
│  ┌──────────────────────────────────────────┐                   │
│  │            NEON DATABASE                  │                   │
│  │         PostgreSQL (Serverless)           │                   │
│  └──────────────────────────────────────────┘                   │
│                                                                  │
│  ┌──────────────────────────────────────────┐                   │
│  │          HETZNER CLOUD                    │                   │
│  │      User VPS Instances (Singapore)       │                   │
│  └──────────────────────────────────────────┘                   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Vercel Deployment

```json
// vercel.json (per app)
{
  "buildCommand": "pnpm build",
  "outputDirectory": ".next",
  "framework": "nextjs"
}
```

### Railway Deployment

```json
// railway.json
{
  "build": {
    "builder": "DOCKERFILE",
    "dockerfilePath": "apps/worker/Dockerfile"
  },
  "deploy": {
    "restartPolicyType": "ON_FAILURE",
    "restartPolicyMaxRetries": 10
  }
}
```

### Worker Dockerfile

```dockerfile
FROM node:22-alpine

WORKDIR /app

# Install pnpm
RUN npm install -g pnpm

# Copy workspace files
COPY pnpm-workspace.yaml package.json pnpm-lock.yaml ./
COPY packages/shared ./packages/shared
COPY apps/worker ./apps/worker

# Install dependencies
RUN pnpm install --frozen-lockfile

# Build shared package
RUN pnpm --filter @clawdhost/shared build

# Build worker
RUN pnpm --filter worker build

EXPOSE 3000

CMD ["node", "apps/worker/dist/index.js"]
```

### Domain Configuration

| Domain | Service | Provider |
|--------|---------|----------|
| clawdhost.tech | Landing App | Vercel |
| app.clawdhost.tech | Main App | Vercel |
| admin.clawdhost.tech | Admin App | Vercel |
| worker.clawdhost.tech | Worker | Railway |
| *.tunnel.clawdhost.tech | User tunnels | Cloudflare |

### SSL/TLS

- Vercel: Automatic SSL via Let's Encrypt
- Railway: Automatic SSL
- Cloudflare: Edge SSL + Origin certificates

---

## Appendix A: Troubleshooting

### Common Issues

#### Provisioning Timeout

**Symptom:** Server stuck in "provisioning" state

**Solutions:**
1. Check Hetzner console for server status
2. Verify cloud-init script completion
3. Check Cloudflare tunnel status
4. Review worker logs for errors

#### Gateway Connection Failed

**Symptom:** Cannot apply configuration via RPC

**Solutions:**
1. Verify gateway service is running: `systemctl status clawdbot-gateway`
2. Check tunnel accessibility
3. Verify token matches database value
4. Check WebSocket connectivity

#### Stripe Webhook Failures

**Symptom:** Payments not triggering provisioning

**Solutions:**
1. Verify webhook secret matches
2. Check Stripe webhook logs
3. Ensure endpoint is accessible
4. Verify signature validation code

### Log Locations

| Service | Location |
|---------|----------|
| Landing/App | Vercel dashboard → Logs |
| Worker | Railway dashboard → Logs |
| VPS Instance | SSH → `journalctl -u clawdbot-gateway` |
| Database | Neon dashboard → Query logs |

---

## Appendix B: API Error Codes

| Code | Meaning | Resolution |
|------|---------|------------|
| 400 | Bad Request | Check request body format |
| 401 | Unauthorized | Verify authentication token |
| 403 | Forbidden | Check permissions/secrets |
| 404 | Not Found | Verify resource exists |
| 409 | Conflict | Config changed, retry with new hash |
| 429 | Rate Limited | Wait and retry |
| 500 | Server Error | Check server logs |
| 502 | Bad Gateway | Worker service unavailable |
| 504 | Gateway Timeout | Operation took too long |

---

## Appendix C: Glossary

| Term | Definition |
|------|------------|
| **MoltBot** | Open-source AI assistant that ClawdHost hosts |
| **BYOK** | Bring Your Own Keys - users provide their AI API keys |
| **Cloudflare Tunnel** | Secure tunnel for accessing private servers |
| **Gateway RPC** | Remote procedure call protocol for MoltBot config |
| **ttyd** | Web-based terminal emulator for server access |
| **Cloud-init** | Cloud instance initialization system |
| **Clerk** | Authentication service for user management |
| **Neon** | Serverless PostgreSQL database service |

---

*Documentation last updated: February 2026*
*Version: 1.0.0*
