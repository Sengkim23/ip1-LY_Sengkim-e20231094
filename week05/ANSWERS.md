# Week 05 — Questions & Answers

### 1. Browser Refresh & SPA Routing
In development, the **Vite development server** answers that request by intercepting unknown routes and serving `index.html` (acting as a Single-Page Application fallback) so Vue Router can take over on the client side. In production, the web server (such as Nginx, Apache, or a cloud host) must be configured with a **fallback rewrite rule** to serve `index.html` for any unmatched path instead of returning a `404 Not Found` error.

---

### 2. Route Guards vs. Backend Authorization
Yes, a student can still create an event because Vue Router guards only run in the browser and can be bypassed using developer tools, `curl`, or a tool like Postman to send a direct `POST` request to the `/events` API endpoint. To truly prevent unauthorized creation, the **backend server / API** must enforce authentication and role-based authorization on every incoming request before modifying the database.

---

### 3. `watch` (`immediate: true`) vs. `onMounted`
When navigating directly from one event detail page to another (for example, from `/events/1` to `/events/2`), Vue Router reuses the same `EventDetailPage` component instance rather than destroying and remounting it. If the data fetch were placed only inside `onMounted`, it would not re-run when the route parameter changes, leaving the page stuck displaying the previous event's data.

---

### 4. `storeToRefs(store)` vs. Direct Destructuring
Pinia stores are reactive objects wrapped in Vue's `reactive()`, so directly destructuring properties like `const { events } = store` breaks reactivity and turns `events` into a plain, static snapshot. Using `storeToRefs(store)` extracts each state property as a reactive `Ref`, ensuring the component automatically updates whenever the store's state changes.

---

### 5. Two-Step Booking & Data Consistency
If the `POST` booking request succeeds but the subsequent `PATCH` request fails, the data becomes inconsistent—a booking record exists in the database, yet the event's available seat count is never decremented, which can lead to overbooking. The server could avoid this by handling the entire booking in a single API endpoint wrapped in a **database transaction**, ensuring that both creating the booking and decrementing the seat count succeed or fail together atomically.