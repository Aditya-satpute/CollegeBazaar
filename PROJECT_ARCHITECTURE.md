# CirQlex Architecture and Interview Guide

This document explains how CirQlex is structured, how its main features are implemented, and how data moves through the system. It is written as a code-backed guide for project discussions and technical interviews.

## 1. Project in one minute

CirQlex is a campus marketplace for IIT Patna students. A user can browse and book listed items, become an owner and list an item, or create and participate in a real-time auction. The platform uses institutional-email verification to keep the marketplace campus-focused.

The application is a JavaScript full-stack system:

| Layer | Technology | Responsibility |
| --- | --- | --- |
| Browser client | React 19, Vite, React Router, Axios, Tailwind CSS, Motion | Pages, forms, routing, shared client state, API calls, and real-time auction UI |
| HTTP API | Node.js, Express 5 | Authentication, item, booking, auction, owner, profile, and notification endpoints |
| Real-time channel | Socket.IO | Auction rooms, bid submission, and live bid/status broadcasts |
| Persistence | MongoDB Atlas, Mongoose | Users, items, bookings, auctions, bids, and reminders |
| Media | Multer, ImageKit | Temporary multipart upload, cloud storage, resize/compression, and WebP delivery |
| Identity and email | JWT, bcrypt, Nodemailer; WorkOS code is also present | Sessions, password/OTP hashing, OTP delivery, and a partially wired Microsoft SSO path |
| Background work | In-process scheduler | Starts and closes auctions, creates the resulting item, and creates a winner booking |

The backend is a modular monolith: one Node.js process hosts both the REST API and Socket.IO, while business areas are separated into routes, controllers, and Mongoose models.

## 2. High-level architecture

```mermaid
flowchart LR
    U[Student / Owner] -->|React UI| SPA[React + Vite SPA]
    SPA -->|REST over Axios| API[Express API]
    SPA <-->|Socket.IO events| WS[Socket.IO server]

    API --> AUTH[JWT protect middleware]
    AUTH --> CTRL[Controllers]
    API --> CTRL
    CTRL --> ODM[Mongoose models]
    WS --> ODM
    SCHED[Auction scheduler<br/>every 10 seconds] --> ODM

    ODM --> DB[(MongoDB Atlas)]
    CTRL --> IMG[ImageKit]
    CTRL --> SMTP[SMTP via Nodemailer]
    SCHED -->|status events| WS
```

### Why this architecture fits the project

- A React single-page application keeps browsing, owner tools, and auction screens in one frontend.
- Express provides a small, easily understood API boundary.
- MongoDB fits the document-shaped marketplace data and allows auction bids to be embedded in an auction document.
- REST handles request/response workflows; Socket.IO is used only where the UI needs low-latency updates.
- ImageKit keeps large image binaries out of MongoDB and delivers transformed URLs instead.

## 3. Repository map

```text
CirQlex/
├── client/
│   ├── src/
│   │   ├── components/       Reusable UI, login modal, cards, navigation
│   │   ├── context/          Global auth/user/item/notification state
│   │   ├── pages/            Marketplace, booking, owner, and auction pages
│   │   ├── App.jsx           Route table and top-level layout
│   │   └── main.jsx          React providers and application bootstrap
│   ├── vite.config.js
│   └── vercel.json           SPA fallback rewrite
├── server/
│   ├── configs/              MongoDB, SMTP, and ImageKit clients
│   ├── controllers/          Business logic grouped by feature
│   ├── middleware/           JWT protection and multipart upload
│   ├── models/               Mongoose schemas
│   ├── routes/               HTTP method/path to middleware/controller mapping
│   ├── utils/                Auction lifecycle scheduler
│   ├── server.js             Express, Socket.IO, route, and scheduler bootstrap
│   └── vercel.json           Server deployment routing
├── Screenshots/
├── README.md
└── PROJECT_ARCHITECTURE.md
```

### Backend request lifecycle

The backend follows a consistent layered path:

```text
HTTP request
  -> Express route
  -> optional Multer middleware
  -> optional JWT protect middleware
  -> controller
  -> Mongoose model(s) / external service
  -> JSON response
```

For example, listing an item is:

```text
POST /api/owner/add-item
  -> upload.single("image")
  -> protect
  -> addItem controller
  -> ImageKit + Item model
  -> { success, message }
```

The order matters: Multer parses the multipart form before the controller reads `req.file`; `protect` verifies the JWT and attaches the database user as `req.user`.

## 4. Frontend implementation

### Application bootstrap and routing

`client/src/main.jsx` mounts the application inside:

1. `BrowserRouter` for client-side navigation.
2. `AppProvider` for shared state and API configuration.
3. `MotionConfig` for UI animations.

`client/src/App.jsx` defines public marketplace pages, booking history, nested `/owner/*` pages, and auction pages. It also reads a `token` query parameter, stores it, and removes it from the URL; this supports the intended SSO callback flow.

### Shared client state

`AppContext.jsx` is the client-side integration layer. It owns:

- the JWT and current user;
- whether the user has the `owner` role;
- the login modal state;
- cached public items;
- auction reminder notifications;
- pickup date/time shared across search and booking pages;
- the configured Axios instance and navigation helper.

On initial load it restores the token from `localStorage` and fetches public items. When a token becomes available, it sets the Axios `Authorization` header, fetches `/api/user/data`, and loads notifications.

### Main route groups

| UI area | Important routes | Purpose |
| --- | --- | --- |
| Marketplace | `/`, `/items`, `/item-details/:id` | Browse, search, inspect, and book items |
| User | `/my-bookings` | View the signed-in user's bookings |
| Owner | `/owner`, `/owner/add-item`, `/owner/add-auction`, `/owner/manage-items`, `/owner/manage-bookings`, `/owner/profile` | Listing, auction creation, inventory, incoming bookings, dashboard, profile, and reminders |
| Auctions | `/auctions`, `/auctions/live/:id`, `/auctions/past` | Upcoming/live auction discovery, real-time bidding, and auction history |

The `/owner` name describes a seller workspace, not a fully privileged administrator boundary. The backend explicitly checks `role === "owner"` for owner bookings and dashboard data, while other owner mutations primarily rely on resource ownership checks.

## 5. Backend implementation

### Server bootstrap

`server/server.js` performs these steps:

1. Loads environment variables.
2. Creates an Express application and an HTTP server.
3. attaches a Socket.IO server to the same HTTP server;
4. connects Mongoose to the `cirqlex_V2` database;
5. registers CORS and JSON parsing;
6. mounts the five route groups;
7. registers auction socket events;
8. starts the auction scheduler;
9. listens on `PORT` or port `3000`.

Sharing one HTTP server is important: REST endpoints and Socket.IO can use the same host and deployment configuration.

### Route/controller separation

Routes declare transport concerns—path, HTTP verb, authentication, and upload parsing. Controllers implement validation, persistence, external-service calls, and responses. Mongoose models centralize document shape, relationships, enum values, defaults, and timestamps.

This separation makes an interview explanation simple: **route decides who handles the request; middleware establishes trusted context; controller performs the use case; model persists the state.**

## 6. Data model

```mermaid
erDiagram
    USER ||--o{ ITEM : owns
    USER ||--o{ BOOKING : makes
    USER ||--o{ BOOKING : receives
    ITEM ||--o{ BOOKING : booked_in
    USER ||--o{ AUCTION : sells
    USER ||--o{ AUCTION : may_win
    AUCTION ||--o{ BID : embeds
    USER ||--o{ BID : places
    USER ||--o{ NOTIFICATION : creates
    AUCTION ||--o{ NOTIFICATION : referenced_by

    USER {
        ObjectId _id
        string name
        string email
        string password
        string role
        boolean isVerified
        string otp
        date otpExpiry
        boolean isRestricted
        string location
    }

    ITEM {
        ObjectId _id
        ObjectId owner
        string title
        string model
        string image
        string category
        string condition
        number pricePerDay
        string location
        boolean isAvaliable
    }

    BOOKING {
        ObjectId _id
        ObjectId item
        ObjectId user
        ObjectId owner
        date pickupDate
        string pickupTime
        string status
        number price
    }

    AUCTION {
        ObjectId _id
        ObjectId sellerId
        ObjectId winnerId
        number basePrice
        number currentHighestBid
        date startTime
        date endTime
        string status
    }

    BID {
        ObjectId bidderId
        string bidderEmail
        number amount
        date timestamp
    }

    NOTIFICATION {
        ObjectId userId
        ObjectId auctionId
        string type
        boolean isRead
    }
```

### Key model choices

- `User` stores a hashed password and hashed OTP. The role enum supports `student`, `owner`, `admin`, and the legacy value `user`.
- `Item.owner` references `User`; removing an item is a soft removal that clears the owner and marks it unavailable.
- `Booking` stores both buyer and owner references so each side can query its own view efficiently.
- `Auction.bids` is embedded because bids belong to one auction and the live room usually needs the whole ordered history.
- `Notification` references both user and auction, allowing a reminder list to populate full auction details.
- The field name `isAvaliable` is misspelled but is consistently used by the current implementation. Renaming it requires a data migration as well as code changes.

## 7. Core flows

### 7.1 Registration, OTP verification, and login

```mermaid
sequenceDiagram
    actor Student
    participant UI as React login UI
    participant API as User API
    participant DB as MongoDB
    participant Mail as SMTP

    Student->>UI: Enter name, IITP email, password
    UI->>API: POST /api/user/register
    API->>API: Validate domain and password length
    API->>API: bcrypt hash password and 6-digit OTP
    API->>DB: Create unverified User with 5-minute OTP expiry
    API->>Mail: Send plain OTP to verified address
    API-->>UI: Registration accepted
    Student->>API: POST /api/user/verify-otp
    API->>DB: Load user and compare hashed OTP
    API->>DB: Mark user verified and clear OTP
    API-->>Student: Return signed JWT
    Student->>API: GET /api/user/data with JWT
    API->>API: protect middleware verifies token
    API->>DB: Load current, non-restricted user
    API-->>Student: User profile and role
```

Implementation details:

- Only `@iitp.ac.in` addresses and two explicit administrator addresses pass registration validation.
- Passwords and OTPs are hashed independently with bcrypt.
- OTPs expire after five minutes and can be regenerated.
- Login is blocked until `isVerified` is true and is also blocked for restricted accounts.
- JWTs contain the user ID. The frontend sends the raw token in the `Authorization` header; the middleware does not expect a `Bearer ` prefix.
- Forgot-password and reset-password endpoints reuse the OTP fields.

**Current integration gap:** the backend exposes OTP verification, resend, forgot-password, and reset-password endpoints, but `Login.jsx` currently only shows register/login forms. On successful registration it stores `data.token`, although registration deliberately returns no token until verification. The next implementation step is an OTP screen that calls `/verify-otp` before saving the JWT.

**Partially implemented alternative:** `userController.js` contains WorkOS/Microsoft SSO functions and `App.jsx` can consume a callback token, but the corresponding SSO routes are not registered in `userRoutes.js` and no login button invokes them.

### 7.2 JWT-protected request

```mermaid
flowchart TD
    A[Axios request] --> B{Authorization header present?}
    B -- No --> X[success: false / not authorized]
    B -- Yes --> C[Verify JWT with JWT_SECRET]
    C -->|invalid or expired| Y[session expired or invalid token]
    C -->|valid id| D[Load User without password]
    D --> E{User exists and is not restricted?}
    E -- No --> Z[Reject request]
    E -- Yes --> F[Attach req.user]
    F --> G[Run controller]
```

This design prevents controllers from trusting a client-supplied user ID for normal REST operations. Controllers derive identity from `req.user`.

### 7.3 Listing an item

```mermaid
sequenceDiagram
    actor Owner
    participant UI as AddItem page
    participant API as Owner API
    participant Auth as protect middleware
    participant Upload as Multer/ImageKit
    participant DB as MongoDB

    Owner->>UI: Enter item details and choose image
    UI->>API: multipart POST /api/owner/add-item
    API->>Upload: Multer writes temporary file
    API->>Auth: Verify JWT and load user
    Auth->>API: req.user
    API->>Upload: Upload bytes to /items
    Upload-->>API: File path
    API->>API: Build 1280px, auto-quality WebP URL
    API->>DB: Create Item with owner = req.user._id
    API-->>UI: Item Added
    UI->>API: Refresh public/owner items
```

Owners can later toggle availability. Deletion is deliberately soft: the record remains for referential/history purposes but `owner` becomes `null` and `isAvaliable` becomes `false`.

The user becomes an owner through `POST /api/owner/change-role`. The UI calls this before sending the user into the owner workspace.

### 7.4 Item discovery and booking

```mermaid
sequenceDiagram
    actor Buyer
    participant UI as React pages
    participant API as Booking API
    participant DB as MongoDB
    participant Owner as Owner workspace

    Buyer->>UI: Browse or search location/date/time
    UI->>API: POST /api/bookings/check-availability
    API->>DB: Find available items at location
    loop Each candidate item
        API->>DB: Find same item/date/time booking
    end
    API-->>UI: Unbooked matching items
    Buyer->>UI: Select item and pickup slot
    UI->>API: POST /api/bookings/create with JWT
    API->>DB: Recheck slot availability
    API->>DB: Load item price and owner
    API->>DB: Create pending Booking
    API-->>UI: Booking Created
    Owner->>API: GET /api/bookings/owner
    Owner->>API: POST /api/bookings/change-status
    API->>DB: Verify booking.owner equals req.user._id
    API->>DB: Set confirmed or cancelled
```

Important implementation points:

- Public item browsing reads only items where `isAvaliable` is true.
- Availability is defined by the tuple `(item, pickup calendar day, pickupTime)`.
- The create endpoint repeats the availability check; it does not rely only on the earlier search result.
- Price and owner are copied from the item on the server, so the client cannot choose the price or seller.
- Booking states are `pending`, `confirmed`, and `cancelled`.
- The dashboard computes revenue from confirmed bookings and shows the three most recent bookings.

The current check-then-create sequence is not atomic. Two near-simultaneous booking requests could both pass the check. A production version should create a normalized slot field and enforce a unique compound index, or use a transaction/reservation document.

### 7.5 Auction creation

Auction creation uses the same multipart/ImageKit pattern as item creation. `POST /api/auctions` assigns the seller from `req.user`, stores the start/end timestamps and base price, and creates the auction in `Scheduled` state. The model initializes `currentHighestBid` from `basePrice`.

```mermaid
stateDiagram-v2
    [*] --> Scheduled: Owner creates auction
    Scheduled --> Active: startTime reached
    Active --> Sold: endTime reached and bids exist
    Active --> Expired: endTime reached and no bids exist
    Sold --> [*]
    Expired --> [*]
```

### 7.6 Real-time bidding

```mermaid
sequenceDiagram
    actor Bidder
    participant UI as LiveAuctionRoom
    participant Socket as Socket.IO server
    participant DB as MongoDB
    participant Room as Auction room clients

    UI->>DB: GET /api/auctions/:id via API
    UI->>Socket: connect and emit join-auction(id)
    Socket->>Room: Join socket to auction ID room
    Bidder->>UI: Submit amount
    UI->>UI: Check login, active state, and amount
    UI->>Socket: place-bid {auctionId, bidderId, email, amount}
    Socket->>DB: Atomic findOneAndUpdate
    Note over Socket,DB: Match Active auction and currentHighestBid < amount
    DB-->>Socket: Updated auction or no match
    alt Bid accepted
        Socket->>Room: emit new-bid
        Socket-->>UI: success acknowledgement
        Room->>Room: Update price and bid list
    else Stale/invalid bid
        Socket->>DB: Read current auction for exact reason
        Socket-->>UI: failure acknowledgement
    end
```

The crucial concurrency decision is the conditional `findOneAndUpdate`:

```js
{
  _id: auctionId,
  status: 'Active',
  currentHighestBid: { $lt: amount }
}
```

The same database operation sets the new highest price and pushes the bid. This prevents two concurrent bidders from both overwriting the current price after separate reads. The losing/stale update fails its predicate and receives a useful reason after the server reloads the auction.

Socket events:

| Event | Direction | Purpose |
| --- | --- | --- |
| `join-auction` | Client → server | Join the room named with the auction ID |
| `place-bid` | Client → server | Attempt an atomic bid and receive acknowledgement |
| `new-bid` | Server → auction room | Broadcast the accepted price and populated bid |
| `auctionStatusUpdated` | Server → all clients | Broadcast scheduler-driven lifecycle changes |

### 7.7 Auction scheduler and settlement

Every ten seconds, `auctionScheduler.js` checks whether Mongoose is connected, then processes lifecycle transitions:

```mermaid
flowchart TD
    T[10-second scheduler tick] --> C{MongoDB connected?}
    C -- No --> SKIP[Skip tick]
    C -- Yes --> S[Find Scheduled auctions with startTime <= now]
    S --> A[Set each to Active and broadcast]
    A --> E[Find Active auctions with endTime <= now]
    E --> B{Does auction have bids?}
    B -- Yes --> SOLD[Set Sold, winner = last bid, final price = highest bid]
    B -- No --> EXP[Set Expired, final price = base price]
    SOLD --> ITEM[Create Item snapshot]
    EXP --> ITEM
    ITEM --> AV{Sold?}
    AV -- Yes --> BOOK[Mark item unavailable and create confirmed winner booking for next day 10:00]
    AV -- No --> OPEN[Keep item available]
    BOOK --> EMIT[Broadcast final status]
    OPEN --> EMIT
```

This settlement design converts every completed auction into the normal `Item`/`Booking` domain:

- A sold auction creates an unavailable item and a confirmed booking for the winning bidder.
- An expired auction creates an available item, allowing it to appear in the regular marketplace.
- The created item snapshots auction details so downstream booking/profile pages can reuse the same components.

This is easy to explain in an interview as an **adapter between the auction workflow and the existing marketplace workflow**.

### 7.8 Auction reminders

A logged-in user can create one reminder per auction. The notification list populates its auction reference so the profile page can render title, image, start time, and base price. Users can mark all reminders read or delete only reminders belonging to themselves.

At present these are stored in-app reminders; there is no timed push/email worker that actively sends a message when an auction is about to begin.

## 8. API map

All paths are mounted beneath the prefixes shown below.

### User — `/api/user`

| Method and path | Auth | Purpose |
| --- | --- | --- |
| `POST /register` | No | Create unverified IITP user and send OTP |
| `POST /login` | No | Validate verified user/password and return JWT |
| `POST /verify-otp` | No | Verify OTP and return JWT |
| `POST /resend-otp` | No | Replace and resend OTP |
| `POST /forgot-password` | No | Send reset OTP |
| `POST /reset-password` | No | Validate OTP and replace password |
| `GET /data` | Yes | Return current user from middleware |
| `PUT /profile` | Yes | Update name/location and optional image |
| `GET /items` | No | List available items with owner summary |
| `POST /restrict-user` | No (current code) | Restrict an account |
| `POST /unrestrict-user` | No (current code) | Remove account restriction |

### Owner — `/api/owner`

| Method and path | Auth | Purpose |
| --- | --- | --- |
| `POST /change-role` | Yes | Promote current user to owner |
| `POST /add-item` | Yes | Upload and create listing |
| `GET /items` | Yes | List current owner's items |
| `POST /toggle-item` | Yes | Toggle an owned item's availability |
| `POST /delete-item` | Yes | Soft-remove an owned item |
| `GET /dashboard` | Yes + owner check | Aggregate item/booking/revenue metrics |
| `POST /update-image` | Yes | Replace profile image |

### Bookings — `/api/bookings`

| Method and path | Auth | Purpose |
| --- | --- | --- |
| `POST /check-availability` | No | Filter by location and free pickup slot |
| `POST /create` | Yes | Create pending booking |
| `GET /user` | Yes | List current user's bookings |
| `GET /owner` | Yes + owner check | List incoming owner bookings |
| `POST /change-status` | Yes + ownership check | Confirm/cancel an owned booking |

### Auctions — `/api/auctions`

| Method and path | Auth | Purpose |
| --- | --- | --- |
| `POST /` | Yes | Upload and schedule an auction |
| `GET /?status=Upcoming\|Active\|Past` | No | Filter auction collection by lifecycle state |
| `GET /:id` | No | Return auction, seller, and populated bidders |

### Notifications — `/api/notifications`

| Method and path | Auth | Purpose |
| --- | --- | --- |
| `POST /add` | Yes | Create an auction reminder |
| `GET /list` | Yes | List reminders with auction data |
| `PUT /mark-read` | Yes | Mark the current user's reminders read |
| `DELETE /:id` | Yes + ownership filter | Delete one reminder |

## 9. Configuration and local execution

The variable names below come from the source code (some differ from the older examples in `README.md`).

### `server/.env`

```dotenv
PORT=3000
MONGODB_URI=mongodb+srv://...
JWT_SECRET=replace-with-a-long-random-secret

SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=...
SMTP_PASS=...
EMAIL_FROM=...

IMAGEKIT_PUBLIC_KEY=...
IMAGEKIT_PRIVATE_KEY=...
IMAGEKIT_URL_ENDPOINT=...

# Optional/partial WorkOS SSO integration
WORKOS_API_KEY=...
WORKOS_CLIENT_ID=...
WORKOS_CONNECTION_ID=...
WORKOS_REDIRECT_URI=http://localhost:3000/api/user/auth/callback
BACKEND_URL=http://localhost:3000
FRONTEND_URL=http://localhost:5173
```

`MONGODB_URI` should be the cluster/base URI because the code appends `/cirqlex_V2`.

### `client/.env`

```dotenv
VITE_BASE_URL=http://localhost:3000
VITE_CURRENCY=Rs.
```

### Run locally

```bash
# terminal 1
cd server
npm install
npm run server

# terminal 2
cd client
npm install
npm run dev
```

## 10. Security, consistency, and scaling review

An interview answer is stronger when it explains both the implemented decisions and the next production steps.

### What is already done well

- Passwords and OTPs are hashed rather than stored in plain text.
- OTPs have short expirations and are cleared after use.
- The auth middleware reloads the user on each protected request, so deleted or restricted users lose access.
- Item and booking mutations check resource ownership.
- Booking price and owner are read server-side instead of trusted from the browser.
- Image payloads live in ImageKit rather than MongoDB.
- Bids use a conditional atomic database update to handle concurrent offers.
- Socket rooms limit bid broadcasts to the relevant auction room.
- The scheduler avoids database work while Mongoose is disconnected.

### Highest-priority improvements

1. **Protect governance endpoints.** `/restrict-user` and `/unrestrict-user` are currently public. Add `protect` plus an `adminOnly` middleware.
2. **Authenticate Socket.IO.** The bid handler currently trusts `bidderId` and `bidderEmail` from the browser. Verify a JWT during the socket handshake and derive the bidder from the authenticated socket.
3. **Complete the OTP UI.** Add verify/resend and reset-password states to the login flow; do not store an undefined token after registration.
4. **Make auction settlement idempotent and transactional.** Multiple app instances may run the scheduler at once. Claim each auction with an atomic status transition, then use a transaction or unique settlement key so only one item/booking is created.
5. **Move scheduling out of the web process.** Vercel/serverless instances are not reliable long-running schedulers. Use a durable worker/queue, cron-triggered endpoint with locking, or a platform scheduler.
6. **Enforce booking uniqueness in MongoDB.** Add a normalized pickup-slot field and a unique compound index or transactional reservation.
7. **Add server-side validation.** Use a schema validator, validate dates and numeric ranges, reject owner self-bids, limit image type/size, and return consistent HTTP status codes.
8. **Harden deployment settings.** Restrict CORS origins, remove SMTP debug logging in production, restore TLS certificate validation, add JWT expiry, and store tokens in secure HttpOnly cookies if the deployment permits it.
9. **Clean temporary uploads.** Multer uses disk storage; remove temporary files after ImageKit upload or use memory storage with size limits.
10. **Add indexes and pagination.** Useful indexes include item availability/location, auction status/start/end time, booking owner/user/date, and notification user/auction. Paginate public lists and bid history for growth.

### Other code-backed limitations to mention honestly

- `connectDB` logs a connection failure but does not rethrow it, so the web server may start without a working database.
- JWTs are signed without an explicit expiration.
- Auction creation requires authentication but does not explicitly require the `owner` role.
- An auction status broadcast is global; `new-bid` is room-scoped.
- The current reminder feature stores rows but does not send scheduled alerts.
- Embedded bid arrays are simple and fast for a campus-scale prototype, but unbounded arrays eventually approach MongoDB document limits; a separate bid collection would scale better.
- No automated test suite is currently defined in either `package.json`.

## 11. Suggested production evolution

```mermaid
flowchart LR
    SPA[React SPA] --> API[Stateless Express API]
    SPA <-->|authenticated Socket.IO| RT[Realtime service]
    API --> DB[(MongoDB replica set)]
    RT --> DB
    API --> Q[Durable job queue]
    Q --> W[Auction/reminder worker]
    W --> DB
    W --> SMTP[Email / push provider]
    API --> IMG[ImageKit]
```

A sensible evolution path is incremental:

1. Finish auth UI and close authorization gaps.
2. Add integration tests around auth, ownership, booking collision, and bid concurrency.
3. Add database indexes and atomic scheduler claims.
4. Move scheduler/reminders into a durable worker.
5. Scale API and Socket.IO independently only after real load demands it; use a Socket.IO Redis adapter if multiple real-time instances need shared room broadcasts.

## 12. Interview-ready explanation

### A 60-second answer

> CirQlex is a campus-focused marketplace built as a React/Vite single-page app backed by an Express and MongoDB modular monolith. REST APIs handle authentication, listings, bookings, profiles, and auction discovery, while Socket.IO handles live bids. JWT middleware loads the current user and controllers use Mongoose models for persistence. Images are uploaded through Multer to ImageKit, so MongoDB stores optimized URLs rather than binaries. Auctions have a scheduled state machine; a background scheduler activates and closes them, and settlement adapts the result into the normal item and booking models. The most important concurrency decision is an atomic MongoDB update that accepts a bid only when the auction is active and the new amount exceeds the stored highest bid.

### Design choices an interviewer may ask about

**Why REST and Socket.IO together?**

CRUD and history retrieval are naturally request/response operations. Bids and lifecycle changes need immediate fan-out, so using Socket.IO only for the real-time path keeps the architecture understandable.

**Why embed bids in an auction?**

At the intended campus scale, the auction and its ordered bids are read together. Embedding reduces joins/queries. If bid volume grew substantially, bids should move to their own indexed collection with pagination.

**How are concurrent bids handled?**

The server does not read a price and then save separately. It performs one conditional `findOneAndUpdate` whose predicate requires `currentHighestBid < amount`. MongoDB applies the update atomically to the document, so a stale competing bid cannot overwrite the winner.

**How is authorization different from authentication?**

JWT verification proves which user is calling. Ownership/role checks decide whether that user can mutate a specific item, booking, or admin resource. The project implements this for several owner operations, and the unprotected governance routes are a known gap to fix.

**What would break first at scale?**

The in-process scheduler can run concurrently on multiple instances, bid arrays grow inside one document, list endpoints are unpaginated, and Socket.IO needs a shared adapter across instances. The first fixes would be idempotent job claims, a durable worker, indexes/pagination, and authenticated horizontally scalable sockets.

**What was the hardest engineering part?**

The auction path combines temporal state, concurrent writes, real-time fan-out, and downstream settlement. The implementation separates these concerns: the database arbitrates bid concurrency, Socket.IO broadcasts accepted state, and the scheduler owns lifecycle transitions and conversion to normal marketplace records.

### Demo flow for an interview

1. Open the home and item pages to explain SPA routing and context-based data loading.
2. Sign in and show how the JWT drives `/api/user/data` and protected requests.
3. Promote/list an item, explaining multipart upload → ImageKit → MongoDB URL.
4. Book an item and show buyer versus owner views and ownership checks.
5. Open the same live auction in two browser windows and place competing bids.
6. Point to the atomic bid predicate and explain why stale bids fail.
7. Show the auction status transition and explain how settlement creates an item and, for a winner, a confirmed booking.
8. Finish with the production improvement list to demonstrate engineering judgment.

## 13. Testing strategy to discuss

The repository does not yet include automated tests, but the architecture has clear test boundaries:

- **Unit tests:** email-domain validation, slot normalization, auction transition decisions, and price rules.
- **Controller/integration tests:** registration/verification/login, restricted-user rejection, item ownership, booking status ownership, and notification isolation.
- **Concurrency tests:** send parallel booking requests for one slot and parallel auction bids; assert one valid winner.
- **Socket tests:** authenticated connection, room isolation, accepted-bid acknowledgement, and broadcast payload.
- **Scheduler tests:** scheduled → active, active → sold/expired, repeated ticks, and exactly-once settlement.
- **Frontend tests:** token restoration, login/OTP states, protected-action prompts, bid reconnect behavior, and empty/error states.
- **End-to-end tests:** register → verify → list → book, plus create auction → bid → settle.

For an interview, emphasize that the highest-value tests are authorization, concurrency, and idempotency tests because those protect money-like state and cross-user boundaries.

---

This guide reflects the repository implementation as inspected, including the current integration gaps. It can therefore be used both to present the working design and to discuss a credible production roadmap.
