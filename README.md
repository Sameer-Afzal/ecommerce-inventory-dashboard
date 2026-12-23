# E-Commerce Inventory & Stock Management Dashboard

Student: Muhammad Sameer Afzal | Roll No. 249624  
Air University Islamabad | BS Artificial Intelligence | Semester 5

## Run
Install Node.js LTS. In this folder run:
```bash
npm install
npm run dev
```
Open the localhost URL printed by Vite. For production, run `npm run build`.

## Features
Add, edit and delete products; search by name/SKU; filter category and stock status; stock badges; inventory metrics; light/dark theme; localStorage persistence; class-based audit logger; responsive dashboard.

## Required React concepts
- `useState`: inventory, form, filters and theme.
- `useEffect`: persist products, update page title and focus the product field.
- `useContext`: shared theme state through ThemeContext.
- `useRef`: focus the product-name input.
- `useMemo`: derive filtered products.
- `useCallback`: memoize save and delete handlers.
- `AuditLogger` class uses `componentDidMount`, `componentDidUpdate` and `componentWillUnmount`.

## CSR vs SSR (approx. 280 words)
Client-Side Rendering (CSR) and Server-Side Rendering (SSR) differ in where the page markup is prepared. In a standard Vite + React single-page application, the server sends a basic HTML document and JavaScript files. The browser downloads and executes the JavaScript, then React builds the interface in the browser. Once loaded, many interactions and view updates happen without requesting a complete new HTML page. CSR works well for highly interactive dashboards, but the first meaningful view can take longer on slower devices or networks because JavaScript must be downloaded and executed.

With SSR, a server renders the initial HTML for a request and sends it to the browser. Frameworks such as Next.js support SSR and other rendering approaches. The browser can show server-rendered content earlier, and React hydrates the page so interactive features become active. SSR can help search engines discover public page content and can improve initial content visibility. However, it requires server-side rendering work, more deployment complexity and potentially greater hosting costs.

For an enterprise e-commerce system, CSR is suitable for a private inventory dashboard used by staff. Search engines usually do not need to index stock-management screens, and the dashboard needs frequent user interaction. A CSR application can be hosted as static files behind a content delivery network. SSR can be more useful for public product and category pages where SEO and fast initial content matter. It also requires attention to server capacity, caching, secure data access and maintenance. A hybrid framework can render public storefront pages on the server while keeping authenticated inventory tools interactive on the client. The appropriate choice depends on whether pages are public, the required first-load experience, traffic levels and the team's hosting resources.

## Test checklist
- [ ] Add, edit and delete a product.
- [ ] Search by name and SKU.
- [ ] Filter by category and stock status.
- [ ] Refresh and confirm product data persists.
- [ ] Toggle light/dark theme.
- [ ] Confirm audit log changes after inventory actions.
- [ ] Run `npm run build`.

## Submission placeholders
GitHub URL: [paste actual repository URL]  
Live deployment URL: [paste actual deployment URL]  
Insert a screenshot of the actual deployed app in the Word submission document.
