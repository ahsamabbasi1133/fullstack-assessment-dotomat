# Fullstack Developer Technical Assessment
**Dotomat Sdn. Bhd. — Fullstack AI-Assisted SaaS Developer Role**

---

## Q1: Streaming Chat API + Token-Based Rate Limiting

Implement a Next.js API route that streams responses from the OpenAI Chat Completions API, with token-based rate limiting to prevent abuse while maintaining low latency.

```javascript
// app/api/chat/route.js

import OpenAI from "openai";

const openai = new OpenAI({
  apiKey: process.env.OPENAI_API_KEY,
});

export async function POST(req) {
  const { messages } = await req.json();

  const response = await openai.chat.completions.create({
    model: "gpt-4o-mini",
    messages,
    stream: true,
  });

  return new Response(response.toReadableStream(), {
    headers: {
      "Content-Type": "text/plain; charset=utf-8",
    },
  });
}
```

**Token-Based Rate Limiting:**

I would use the Token Bucket algorithm with Redis. Each user or IP gets a limited number of tokens that refill over time. Every API request consumes a token; if no tokens remain, the server returns HTTP 429 (Too Many Requests). Redis provides fast in-memory operations and atomic updates, ensuring low latency and preventing abuse before requests reach the OpenAI API.

For finer control, rate limiting can be tied to actual LLM token usage (from the OpenAI response) rather than just request count — this ties abuse prevention directly to cost, which is more accurate for LLM-backed APIs. The check should also run in middleware, before the request reaches OpenAI, so blocked requests never incur API cost.

---

## Q2: System Prompt for Structured Data Extraction

Draft a system prompt for an AI agent that extracts structured JSON data (name, issue category, sentiment score) from unstructured customer support emails.

```
You are an AI agent specialized in extracting structured information from customer support emails.

Your task is to analyze the given customer email and extract the following information:

1. Name: Extract the customer's full name if available. If the name is missing, return "Unknown".
2. Issue Category: Classify the customer's main issue into one of the following categories:
   - Billing
   - Technical Support
   - Account Access
   - Product Inquiry
   - Complaint
   - Other
3. Sentiment Score: Assign a sentiment score based on the customer's tone:
   - Positive: 0.6 to 1.0
   - Neutral: 0.4 to 0.5
   - Negative: 0.0 to 0.3

Return the output strictly as valid JSON. Do not include explanations, comments, or additional text.

Output format:
{
  "name": "Customer Name",
  "issue_category": "Category",
  "sentiment_score": 0.0
}

Rules:
- Only extract information explicitly available in the email.
- Do not assume or invent missing details.
- If information is unavailable, use the defined default values.
- Ensure the JSON format is always valid.
```

**Three techniques to ensure consistent output and minimize hallucinations:**

1. **Strict schema + explicit output format** — Defining exact field names and a fixed JSON structure removes ambiguity and reduces the model's freedom to deviate.
2. **Closed category list** — Giving a fixed set of allowed categories (instead of free text) prevents the model from inventing new labels.
3. **Explicit "don't invent" rule + defaults** — Telling the model to use defined default values (like "Unknown") when data is missing, rather than guessing, directly reduces hallucination.

---

## Q3: Multi-Tenant PostgreSQL Schema — RLS vs tenant_id

Design a PostgreSQL schema for a multi-tenant SaaS application, compare Row-Level Security vs. a tenant_id column approach, and recommend one for a startup MVP.

```sql
-- Stores organizations/customers using the SaaS platform
CREATE TABLE tenants (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Application users
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL REFERENCES tenants(id),
    email VARCHAR(255) NOT NULL,
    password_hash TEXT NOT NULL,
    role VARCHAR(50) DEFAULT 'user',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Example business data table
CREATE TABLE projects (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL REFERENCES tenants(id),
    name VARCHAR(255) NOT NULL,
    description TEXT,
    created_by UUID REFERENCES users(id),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Indexes for faster tenant-based queries
CREATE INDEX idx_users_tenant_id ON users(tenant_id);
CREATE INDEX idx_projects_tenant_id ON projects(tenant_id);
```

**RLS vs tenant_id Approach:**

Row-Level Security (RLS) provides stronger security because PostgreSQL enforces tenant isolation at the database level — even if a developer forgets a `WHERE tenant_id = ...` clause in application code, RLS still blocks cross-tenant access. This removes a whole class of human error, at the cost of added setup complexity and a small performance overhead from policy checks on every query.

The tenant_id column approach is simpler and faster to implement, and performs well with proper indexing, but it relies entirely on the application layer to filter correctly — a single missed filter in one query can leak data across tenants.

**Recommendation for Startup MVP:**

For a startup MVP, I recommend the tenant_id column approach for speed of development, but paired with an ORM-level safeguard (e.g., a Prisma middleware or query builder wrapper that automatically injects `tenant_id` into every query) rather than relying purely on developers remembering to filter manually. This keeps development fast while reducing the human-error risk. As the product matures and compliance/security requirements grow, this can be upgraded to full RLS for defense-in-depth.

---

## Q4: Refactoring React Component into Custom Hooks

Refactor a component that mixes business logic, API calls, and UI rendering into smaller, testable hooks.

```javascript
// Custom hook: extracts data-fetching + state logic out of the UI
import { useState, useEffect } from "react";
import axios from "axios";

export function useProjects() {
  const [projects, setProjects] = useState([]);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState(null);

  const fetchProjects = async () => {
    try {
      setLoading(true);
      setError(null);

      const response = await axios.get("/api/projects");
      setProjects(response.data);
    } catch (err) {
      setError(err.message);
    } finally {
      setLoading(false);
    }
  };

  useEffect(() => {
    fetchProjects();
  }, []);

  return {
    projects,
    loading,
    error,
    refreshProjects: fetchProjects
  };
}
```

**Refactored Component:**

```javascript
function ProjectList() {
  const { projects, loading, error } = useProjects();

  if (loading) return <p>Loading...</p>;
  if (error) return <p>{error}</p>;

  return (
    <div>
      {projects.map(project => (
        <div key={project.id}>{project.name}</div>
      ))}
    </div>
  );
}
```

**Benefits of Modular Structure:**

1. **Better Maintainability** — Separating API calls and business logic from UI makes code easier to read, modify, and debug. Hooks are reusable across components.
2. **Improved Testability** — Business logic inside hooks can be unit tested independently, without rendering the full UI component.
3. **Better AI-Copilot Code Generation Accuracy** — Clear separation of concerns gives AI coding assistants smaller, more focused contexts. When logic is organized into hooks/components/services, AI tools generate more accurate code because they understand each module's single responsibility instead of guessing from one large mixed component.

---

## Q5: Secure Stripe Webhook Handler

Write a secure webhook handler for Stripe subscription events, with idempotency and transactional database updates.

```javascript
import Stripe from "stripe";
import express from "express";
import db from "./db.js";

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY);
const router = express.Router();

router.post(
  "/webhook",
  express.raw({ type: "application/json" }), // must be raw body for signature check
  async (req, res) => {
    const signature = req.headers["stripe-signature"];
    let event;

    try {
      event = stripe.webhooks.constructEvent(
        req.body,
        signature,
        process.env.STRIPE_WEBHOOK_SECRET
      );
    } catch (error) {
      return res.status(400).send(`Webhook Error: ${error.message}`);
    }

    try {
      const eventId = event.id;

      // Idempotency check: prevent duplicate processing
      const existingEvent = await db.query(
        "SELECT id FROM webhook_events WHERE event_id = $1",
        [eventId]
      );

      if (existingEvent.rows.length > 0) {
        return res.status(200).json({ received: true });
      }

      await db.transaction(async (client) => {
        await client.query(
          `INSERT INTO webhook_events(event_id, processed_at) VALUES($1, NOW())`,
          [eventId]
        );

        if (
          event.type === "customer.subscription.updated" ||
          event.type === "customer.subscription.created"
        ) {
          const subscription = event.data.object;
          await client.query(
            `UPDATE users
             SET subscription_status = $1, subscription_id = $2, updated_at = NOW()
             WHERE stripe_customer_id = $3`,
            [subscription.status, subscription.id, subscription.customer]
          );
        }

        if (event.type === "customer.subscription.deleted") {
          const subscription = event.data.object;
          await client.query(
            `UPDATE users
             SET subscription_status = 'canceled', updated_at = NOW()
             WHERE stripe_customer_id = $1`,
            [subscription.customer]
          );
        }
      });

      res.status(200).json({ received: true });
    } catch (error) {
      console.error(error);
      res.status(500).json({ error: "Webhook processing failed" });
    }
  }
);

export default router;
```

```sql
CREATE TABLE webhook_events (
    id SERIAL PRIMARY KEY,
    event_id VARCHAR(255) UNIQUE NOT NULL,
    processed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

**Idempotency Strategy:**

Stripe can send the same webhook event multiple times due to retries or network issues. To handle this:
- Store every processed Stripe `event.id` in a `webhook_events` table.
- Before processing, check if that event ID already exists — if so, return `200 OK` immediately and skip processing.
- Wrap the event-logging and the subscription update in a single database transaction, so both succeed or both roll back together.

**Note:** if the app uses a global `express.json()` middleware, this webhook route must be excluded from it (or placed before it), since Stripe signature verification requires the *raw* unparsed request body.

**Database Transaction Logic:**
1. Start transaction.
2. Insert Stripe event ID into `webhook_events`.
3. Update user's subscription status based on the event.
4. Commit only if all steps succeed; rollback on any failure.

This ensures webhook authenticity (via signature check), no duplicate updates (via idempotency), and consistent DB state even during partial failures.

---

## Q6: 48-Hour MVP Plan — YouTube Transcript to SEO Blog SaaS

Outline a 48-hour execution plan to build an MVP that converts YouTube transcripts into SEO-optimized blog drafts.

**Tech Stack:**
- Frontend: React.js / Next.js, Tailwind CSS
- Backend: Node.js + Express (or Next.js API routes)
- Database: PostgreSQL + Prisma ORM
- AI: OpenAI API (GPT models) for summarization/blog generation, with reusable SEO prompt templates
- Auth: NextAuth.js or Clerk
- Deployment: Vercel (frontend), Railway/Supabase (backend + DB)
- External: YouTube Data API + a transcript extraction library

**Plan:**

- **Hours 0–8 — Setup & Architecture:** Scaffold Next.js app, configure Tailwind, set up Postgres, implement auth, design schema (users, projects, generated_blogs, usage_history). Goal: working SaaS foundation with accounts.
- **Hours 8–24 — Core AI Workflow:** YouTube URL input → transcript extraction → AI pipeline (blog title, keyword extraction, SEO headings, meta description, structured draft) → markdown/HTML output. Goal: user pastes a link and gets a full blog draft.
- **Hours 24–40 — Product UX:** Dashboard to view/edit/export generated blogs, save to DB, basic usage limits. Goal: complete MVP user flow.
- **Hours 40–48 — Testing & Deployment:** Test AI output quality, fix errors, refine prompts, add error handling, deploy, set up basic monitoring. Goal: production-ready MVP.

**Three Most Critical Features to Ship First:**

1. **Transcript-to-Blog AI Generator** — the core value prop: turn a transcript into a structured blog post with headings and paragraphs.
2. **SEO Optimization Engine** — SEO title, meta description, keywords, heading structure.
3. **Dashboard & Content Management** — view, save, edit, and export generated blogs.

**AI Workflows to Accelerate Development:**

1. **AI-assisted coding** — use an AI coding assistant to generate boilerplate, API routes, and DB models, and to debug quickly (requirement → AI draft → review → test → refine).
2. **Prompt engineering workflow** — build reusable, versioned prompt templates (e.g., "Convert this transcript into a 1500-word SEO blog with H1/H2 headings, keywords, meta description, and an engaging intro") to keep output quality consistent.
3. **AI-assisted testing & docs** — use AI to generate test cases, flag security issues, and draft API documentation.

---

## Q7: Real-Time Notification Feed with SSE

Implement a real-time notification feed using Server-Sent Events, including reconnection handling on the frontend.

**Backend (Node.js + Express):**

```javascript
import express from "express";

const app = express();
const clients = new Set();

app.get("/api/notifications", (req, res) => {
  res.setHeader("Content-Type", "text/event-stream");
  res.setHeader("Cache-Control", "no-cache");
  res.setHeader("Connection", "keep-alive");

  res.write(`data: ${JSON.stringify({ message: "Connected to notification stream" })}\n\n`);

  clients.add(res);

  req.on("close", () => {
    clients.delete(res);
  });
});

function sendNotification(notification) {
  const data = `data: ${JSON.stringify(notification)}\n\n`;
  clients.forEach((client) => client.write(data));
}

// Example: send a notification every 10 seconds
setInterval(() => {
  sendNotification({
    id: Date.now(),
    type: "message",
    title: "New Update",
    content: "Your report has been generated successfully"
  });
}, 10000);

app.listen(3000, () => console.log("SSE server running on port 3000"));
```

**Frontend (React custom hook):**

```javascript
import { useEffect, useState } from "react";

export function useNotifications() {
  const [notifications, setNotifications] = useState([]);
  const [connected, setConnected] = useState(false);

  useEffect(() => {
    let eventSource;
    let retryTimeout;

    const connect = () => {
      eventSource = new EventSource("http://localhost:3000/api/notifications");

      eventSource.onopen = () => setConnected(true);

      eventSource.onmessage = (event) => {
        try {
          const data = JSON.parse(event.data);
          setNotifications((prev) => [...prev, data]);
        } catch (error) {
          console.error("Invalid SSE data", error);
        }
      };

      eventSource.onerror = () => {
        setConnected(false);
        eventSource.close();
        retryTimeout = setTimeout(connect, 5000); // reconnect after 5s
      };
    };

    connect();

    return () => {
      clearTimeout(retryTimeout);
      if (eventSource) eventSource.close();
    };
  }, []);

  return { notifications, connected };
}
```

**How it works:**

1. **Backend** keeps an open HTTP connection using `text/event-stream`, tracks connected clients, and pushes events via `res.write()`.
2. **Frontend** uses the native `EventSource` API to receive streamed events and parse incoming JSON.
3. **Reconnection** — `onerror` detects a dropped connection, closes it, and retries after a delay; cleanup on unmount prevents leaks.

**Note:** SSE is unidirectional (server → client only). If the client also needs to send data back in real time (e.g., acknowledgments), WebSocket would be the better choice.

---

## Q8: Async CSV Import Job Processing (50,000 Rows)

Design an asynchronous job processing flow for importing large CSV files, comparing a message queue vs background threads.

**Architecture Flow:**

```
User Uploads CSV → API Server → Store CSV (S3/Cloud Storage) → Create Import Job Record
→ Add Job to Message Queue (BullMQ/Redis Streams) → Background Worker Processes CSV in Chunks
→ Update Job Progress in DB → Send WebSocket Notification → User Receives Completion Status
```

```sql
CREATE TABLE import_jobs (
    id UUID PRIMARY KEY,
    user_id UUID NOT NULL,
    file_name VARCHAR(255),
    status VARCHAR(50) DEFAULT 'pending',
    total_rows INT,
    processed_rows INT DEFAULT 0,
    progress INT DEFAULT 0,
    error_message TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    completed_at TIMESTAMP
);
```

**Message Queue vs Background Threads:**

A message queue (BullMQ/Redis Streams) is the better fit for production: it's scalable, persists jobs so nothing is lost on a server crash, supports automatic retries, allows multiple workers to process concurrently, and gives built-in progress/monitoring hooks.

Background threads are simpler to set up but don't survive a server restart, don't scale horizontally as easily, and require retry/monitoring logic to be built by hand.

**Recommendation:** BullMQ + Redis for a SaaS app importing 50,000+ rows — better fault tolerance, concurrency, and a smoother user experience.

**Worker (BullMQ + WebSocket progress updates):**

```javascript
import { Worker } from "bullmq";
import { updateJobProgress } from "./database.js";
import { sendNotification } from "./socket.js";

const worker = new Worker(
  "csv-import",
  async (job) => {
    const { jobId, rows } = job.data;
    const total = rows.length;

    for (let i = 0; i < total; i++) {
      await importRow(rows[i]);

      const progress = Math.round(((i + 1) / total) * 100);
      await updateJobProgress(jobId, progress, i + 1);
      await job.updateProgress(progress);
    }

    await updateJobProgress(jobId, 100, total);

    sendNotification(job.data.userId, {
      type: "IMPORT_COMPLETE",
      jobId,
      message: "CSV import completed successfully"
    });

    return { success: true };
  },
  { connection: { host: "localhost", port: 6379 } }
);
```

**WebSocket server:**

```javascript
import { Server } from "socket.io";

const io = new Server(3001, { cors: { origin: "*" } });
const userSockets = new Map();

io.on("connection", (socket) => {
  socket.on("register", (userId) => {
    userSockets.set(userId, socket.id);
  });
});

export function sendNotification(userId, data) {
  const socketId = userSockets.get(userId);
  if (socketId) {
    io.to(socketId).emit("job-update", data);
  }
}
```

**Frontend listener:**

```javascript
import { useEffect } from "react";
import { io } from "socket.io-client";

export function useImportNotifications(userId) {
  useEffect(() => {
    const socket = io("http://localhost:3001");
    socket.emit("register", userId);

    socket.on("job-update", (data) => {
      console.log("Import Status:", data);
    });

    return () => socket.disconnect();
  }, [userId]);
}
```
