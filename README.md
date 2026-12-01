# RideSwift UI | Ride Booking and Driver Dispatch Simulator

RideSwift is a San José State University course project that connects two workflows in one React app. A rider enters a trip, chooses a ride, and confirms a simulated payment. A driver can pick up that same booking in the browser, accept or reject it, and run it through a simulated completion.

## How a ride moves through the app

| Step | What happens |
| --- | --- |
| Rider onboarding | Demo email sign-in and sign-up create a customer profile. The Google and Apple buttons also create demo profiles locally. Riders can view or edit profile details and see sample activity and billing screens. |
| Trip request | The form checks for pickup and drop-off text and offers pickup-time and rider selection controls. The map uses fixed Palo Alto and Mountain View coordinates. Entered addresses are carried through the booking UI. |
| Ride selection and payment | The app shows a sample UberX option with a fare and arrival estimate. It carries the route text and price to checkout in `sessionStorage`. Checkout uses a saved demo payment method and writes the active ride to the same browser tab. |
| Driver dispatch | A separate demo driver profile opens the dashboard. The dashboard checks for a new ride on entry and polls every five seconds while online. Accepting updates the session record, rejecting clears it, and starting the ride schedules its completion. |
| Activity and billing | Activity and billing use separate sample data. Billing supports filtering and displays distance, duration, and quoted and actual prices from fixtures. |

## Design and stack

- **Application** uses React 18, TypeScript, React Router 6, React Context and Vite 5 with SWC. [App routes](src/App.tsx) · [User context](src/contexts/UserContext.tsx) · [Build configuration](vite.config.ts)
- **Interface** uses Tailwind CSS, shadcn/ui and Radix UI primitives, Lucide icons, and toast feedback. Driver forms use React Hook Form and Zod. Mapbox GL JS renders the map and the pickup, drop-off, and driver markers. [Driver sign-in](src/pages/DriverLoginPage.tsx) · [Map component](src/components/Map.tsx)
- **State** uses `localStorage` for demo profiles and sign-in flags, and `sessionStorage` for the ride handoff. The handoff requires the same tab. React component state handles the dashboard's current ride list and notifications. [Ride request](src/pages/RidePage.tsx) · [Payment](src/pages/PaymentPage.tsx) · [Driver dashboard](src/pages/DriverDashboardPage.tsx)

The browser prototype covers the interaction from booking through driver completion. Authentication, dispatch and payment are simulated. Map tiles come from Mapbox, while trip coordinates and driver position are fixtures. The app has no pricing model, geocoding, shared backend, or payment gateway.

## Local verification and demo values

| Check | Result |
| --- | --- |
| Production build | Vite 5.4.10 processed 1,748 modules. Main JS was 2,120.66 kB minified and 593.76 kB gzipped. Main CSS was 100.29 kB minified and 15.60 kB gzipped. The build flagged the JS chunk for exceeding 500 kB. |
| TypeScript | `tsc --noEmit -p tsconfig.app.json` passed. |
| Browser smoke test | Headless Chrome completed customer sign-in, trip search and selection, simulated checkout, and driver acceptance, start and completion, all in the same tab. |
| ESLint | 3 errors and 8 warnings in the existing source. |
| Rider demo | One UberX option shows up to 4 passengers, a 4-minute estimate and a $24.99 fare. Checkout allocates 80% to the base fare and 20% to the service fee, displayed as $19.99 and $5.00. The payment confirmation uses a 2-second delay. |
| Ride and driver fixtures | Selection writes a 5.2-mile, 30-minute placeholder. Payment replaces it with a simulated distance from 2 to under 7 miles. Driver polling runs every 5 seconds while online, and completion clears the ride after 10 seconds. |
| Activity and billing fixtures | Activity shows 2 sample rides ($45.00 and $22.50). Billing ships 4 sample trips spanning 5.8 to 15.2 miles, with actual fares from $14.25 to $32.60. |

The fare, ETA, distance and timers are inputs to the demo. Build sizes describe generated files from one local build.

## Run it locally

```sh
npm ci
npm run dev
```

Vite serves the app on port 8080 by default. Open the address printed in the terminal.

1. Sign in with a demo email and password. Use fictional details.
2. Open `/ride`, enter a pickup and drop-off, then search and choose UberX. Complete the simulated checkout with the default sample card.
3. In the same tab, go to `/driver/login` and sign in with a second demo email and a non-empty demo password. Accept the request on the dashboard and select **Start Ride**. The active ride clears when the completion timer ends.

```sh
npm run build
npm run preview
npx tsc --noEmit -p tsconfig.app.json
npm run lint
```

For a static deployment, serve the Vite output in `dist/` and route direct requests such as `/ride` and `/driver/dashboard` to `index.html`. Map tiles require a network connection and a valid Mapbox public token.
