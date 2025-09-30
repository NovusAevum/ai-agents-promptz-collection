# Next.js App Router: Enterprise Development Standards

> We build resilient, high-performance web experiences, not just pages. Every component is a server component by default, and client-side interactivity is a deliberate, surgical choice.

---

## 1. Guiding Principles
- **Server Components First**: The default is always a React Server Component (RSC). Only add the `'use client';` directive when state, effects, or browser-only APIs are absolutely necessary. This is our primary performance strategy.
- **Colocation**: Place components, tests, and related files within the route directory they belong to (e.g., `/app/dashboard/_components/`). Private folders (`_components`) are mandatory for non-routable assets.
- **Explicit Data Fetching**: All data fetching must occur in Server Components using `fetch` with appropriate caching (`cache`, `next: { revalidate: ... }`) or via Server Actions. Data should be passed down to Client Components as props.

---

## 2. Directory & File Conventions
- **Routing**: All pages must be in a `page.tsx` file. Dynamic routes use the `[folderName]` convention.
- **Layouts**: Use `layout.tsx` for shared UI and `template.tsx` for re-rendering layouts on navigation.
- **Loading & Error UI**: Every route segment with data fetching MUST have a corresponding `loading.tsx` and `error.tsx` file for a resilient user experience.

---

## 3. Component Rules: Server vs. Client

#### 👍 Do: Keep Components on the Server
- Fetching data directly.
- Accessing backend resources (databases, internal APIs).
- Keeping large dependencies out of the client bundle.

```typescript
// app/dashboard/page.tsx
import { db } from '@/lib/db';
import { DataTable } from './_components/data-table';

export default async function DashboardPage() {
  const data = await db.query('SELECT * FROM projects');
  // This component is fast, secure, and has a zero client-side footprint.
  return <DataTable data={data} />;
}



👎 Don't: Prematurely Opt-in to the Client
Avoid making a whole page a Client Component just for one interactive element.

```TypeScript
// AVOID THIS PATTERN
'use client'; // This makes the entire data-fetching component client-side
import { useState, useEffect } from 'react';

export default function DashboardPage() {
  const [data, setData] = useState(null);
  useEffect(() => {
    fetch('/api/projects').then(res => res.json()).then(setData);
  }, []);
  // ...
}


## 4. Best Practices

- Server Actions: For all form submissions and data mutations, use Server Actions. This is the standard. It keeps logic on the server and reduces client-side JavaScript.

- State Management: Use URL state (useRouter, useSearchParams) for simple state. For complex global state, use a context provider that is isolated to a specific client-side subtree, never at the root layout.