[Ethics Video](https://youtu.be/dQtxoCVQnIo?si=6xsy14jM-QTp0x29)

## Table of Contents

1. [Value Proposition](#1-value-proposition)
   - [1.1 App Value Proposition](#11-app-value-proposition)
   - [1.2 Justification](#12-justification)
2. [Implemented Features](#2-implemented-features)
   - [2.1 Sprint 2 Features](#21-sprint-2-features)
   - [2.2 Sprint 3 Features](#22-sprint-3-features)
3. [Sprint 4 Features by Platform](#3-sprint-4-features-by-platform)
   - [3.1 Flutter Subgroup](#31-flutter-subgroup)
   - [3.2 Kotlin Subgroup](#32-kotlin-subgroup)
4. [New Views Implemented](#4-new-views-implemented)
   - [4.1 Flutter Views](#41-flutter-views)
   - [4.2 Kotlin Views](#42-kotlin-views)
5. [Business Questions](#5-business-questions)
   - [5.1 Business Question Types Reference](#51-business-question-types-reference)
   - [5.2 Sprint 2 Business Questions](#52-sprint-2-business-questions)
   - [5.3 Sprint 3 Business Questions](#53-sprint-3-business-questions)
   - [5.4 Sprint 4 Business Questions](#54-sprint-4-business-questions)
6. [Eventual Connectivity Strategy](#6-eventual-connectivity-strategy)
   - [6.1 Flutter Eventual Connectivity Strategy](#61-flutter-eventual-connectivity-strategy)
   - [6.2 Kotlin Eventual Connectivity Strategy](#62-kotlin-eventual-connectivity-strategy)
7. [Local Storage Strategy](#7-local-storage-strategy)
   - [7.1 Flutter Local Storage Strategy](#71-flutter-local-storage-strategy)
   - [7.2 Kotlin Local Storage Strategy](#72-kotlin-local-storage-strategy)
8. [Multi-threading / Concurrency Strategy](#8-multi-threading--concurrency-strategy)
   - [8.1 Flutter Concurrency Strategy](#81-flutter-concurrency-strategy)
   - [8.2 Kotlin Concurrency Strategy](#82-kotlin-concurrency-strategy)
9. [Caching Strategy](#9-caching-strategy)
   - [9.1 Flutter Caching Strategy](#91-flutter-caching-strategy)
   - [9.2 Kotlin Caching Strategy](#92-kotlin-caching-strategy)
10. [Micro-optimization Strategies](#10-micro-optimization-strategies)
    - [10.1 Selected Feature or Component for Micro-optimization](#101-selected-feature-or-component-for-micro-optimization)
    - [10.2 Profiling Before Optimization](#102-profiling-before-optimization)
    - [10.3 Optimization Implementation](#103-optimization-implementation)
    - [10.4 Profiling After Optimization](#104-profiling-after-optimization)
    - [10.5 Results Comparison](#105-results-comparison)

---
## 1. Value Proposition

### 1.1 App Value Proposition

AndesHub is a secure and university-exclusive marketplace designed specifically for students from Universidad de los Andes. The application provides students with a centralized platform to buy and sell academic and personal products in a safer, more organized, and more efficient way than traditional informal channels such as WhatsApp groups or Instagram stories. By restricting access to verified university members through institutional authentication, AndesHub creates a trusted digital environment where students can interact with greater confidence and lower risk of fraud or identity misrepresentation.

The platform delivers value through a wide set of implemented features focused on usability, security, and performance. Students can publish products with structured listings, upload photos, apply filters, browse trending categories, save products as favorites, manage listings, and communicate directly with sellers. Features such as offline draft persistence, cached product browsing, resilient receipt uploads, optimistic UI updates, and eventual connectivity strategies improve the reliability of the app under real-world mobile conditions. Additionally, sellers can edit products, track product views and favorites, receive notifications about product activity, and manage drafts locally without losing information.

The implemented Business Questions also contribute directly to the platform’s value proposition by transforming user interactions into actionable insights. AndesHub collects and analyzes data related to user engagement, authentication preferences, product visibility, draft publication behavior, transaction methods, and feature adoption. These analytics allow the platform to continuously improve the user experience, optimize navigation flows, evaluate the usefulness of implemented features, and better understand student marketplace behavior. For example, metrics such as the percentage of sellers editing listings, the ratio of NFC logins versus traditional authentication, and the percentage of products published from drafts help guide future product decisions and platform improvements.

The proposed revenue model strengthens the sustainability of the platform while keeping the service free for students. Instead of charging transaction commissions, AndesHub operates through targeted advertising and strategic partnerships focused on the university community. Businesses such as bookstores, cafeterias, tutoring services, technology stores, and student entrepreneurs can promote products or services directly to a highly relevant audience. This approach maintains a frictionless buying and selling experience while generating revenue through sponsored posts, featured listings, and banner advertisements.

The collected data generated by the application further increases the platform’s strategic value. AndesHub gathers information about trending categories, user preferences, delivery methods, product engagement, and transaction activity. This data supports decision-making for future platform improvements and allows the application to personalize experiences, optimize recommendations, and identify high-demand product categories within the university ecosystem.

### 1.2 Justification

AndesHub provides value because it directly addresses the main problems students currently face when buying and selling products inside the university community: insecurity, disorganization, lack of visibility, and inefficient communication channels. Existing alternatives such as Instagram, WhatsApp groups, or Facebook Marketplace are not designed for structured academic commerce, making it difficult for students to find relevant products quickly or verify the identity of the other person involved in a transaction. AndesHub solves these problems by creating a dedicated marketplace tailored specifically to the needs of university students.

The implemented features support this value proposition by improving both trust and usability. Authentication using institutional university credentials guarantees that users belong to the university community, increasing confidence during transactions. Features such as structured catalogs, advanced search filters, favorites, cached browsing, and offline support reduce friction and allow students to interact with the platform efficiently even under unstable network conditions. Transaction-oriented features such as receipt uploads, transaction states, seller confirmation flows, and notification systems create a more reliable purchase process compared to informal social media interactions.

The app also provides value through its technical architecture and performance-oriented design. Eventual connectivity strategies ensure that users do not lose information during network interruptions, while caching systems, local databases, and optimized image handling improve responsiveness and reduce loading times. These technical decisions are especially important in a mobile university environment where users frequently switch between Wi-Fi and mobile data connections while moving around campus.

The collected analytics and Business Questions demonstrate that the platform is not only a marketplace, but also a data-driven system capable of evolving according to real user behavior. By analyzing how students interact with features such as favorites, product editing, drafts, notifications, and authentication methods, AndesHub can continuously adapt its functionality to improve engagement and marketplace efficiency. This combination of user-centered design, technical resilience, secure access, and actionable analytics makes AndesHub a valuable solution for peer-to-peer commerce within the university community.


---

## 2. Implemented Features

> The Wiki must list all functionalities delivered in the sprint and differentiate which ones belong to Sprint 2, Sprint 3, and Sprint 4.

### 2.1 Sprint 2 Features

#### 1. Authentication
- Onboarding: 3-slide intro with page indicators and navigation
- Registration: university email validation (@uniandes.edu.co), major autocomplete, password strength validation
- Login: JWT-based session with access/refresh tokens, password visibility toggle
- Auth Gate: determines initial screen on startup, validates token, auto-refreshes when expired, handles logout

#### 2. Home
- Hero banner with gradient overlay
- Trending categories fetched from API with Material icons
- Recent listings carousel: horizontal scroll, cached images, tap to detail

#### 3. Catalog
- Product grid: 2-column layout, pull-to-refresh, loading/error states
- Search bar: text input for product search
- Filters: category chips, price sort (low/high), condition filter, multi-filter bottom sheet with clear all
- Category strip: horizontal scrollable icons with selection highlight
- Location-based "Near you" section: shows products near user's current campus building via GPS

#### 4. Product Detail
- Full product info: hero image, title, price, condition, description, location
- Seller info: name, major, avatar
- View count badge: visible only to the product owner
- Automatic view registration: registered only when a non-owner opens the product

#### 5. Post an Item
- Photo capture: camera or gallery, preview, remove
- Form: title, description, category autocomplete, condition chips, building location autocomplete, price
- Post as: choose between Personal Profile or a Store
- Full validation: all fields required, character limits enforced
- Auto-navigate to Home on successful submission

#### 6. Profile
- Profile display: avatar, name, major, email
- My listings grid: 2-column, tap to detail
- Edit profile: name, major, avatar upload from gallery, optional password change
- Delete listing: confirmation dialog, auto-removes from list
- Logout

#### 7. Navigation
- Bottom nav bar: 5 tabs (Home, Catalog, Post, Favorites, Profile)
- Post tab opens as full-screen modal dialog
- IndexedStack preserves state across tab switches

#### 8. Core Services
- API Service: auth, products, profile, image upload, trending, stats endpoints
- Storage Service: secure token persistence
- Location Service: GPS permission handling, campus boundary check, nearest building + nearby buildings calculation
- Image Picker: camera/gallery with compression

#### 9. Design
- Context-aware theme: light mode 6 AM–6 PM, dark mode 6 PM–6 AM
- Custom color scheme: gold/olive accents, Plus Jakarta Sans font, Material 3
- Consistent feedback: loading spinners, inline validation errors, snackbars, pull-to-refresh

#### 10. Technical / Architectural Features
- RESTful API integration (NestJS backend)
- MVVM architecture

### 2.2 Sprint 3 Features

#### Authentication
- **Onboarding:** 3-slide intro with page indicators and navigation
- **Registration:** university email validation (`@uniandes.edu.co`), major autocomplete, password strength validation, phone number
- **Login:** JWT-based session with access/refresh tokens, password visibility toggle, pre-filled email from last successful login
- **Forgot Password:** request reset link by email
- **Auth Gate:** validates stored token on startup, auto-refreshes when expired, routes the user to onboarding / login / home as appropriate; full logout flow

#### Home
- Hero banner with gradient overlay
- Trending categories carousel (fetched from API, populated with Material icons)
- Recent listings horizontal carousel (cached images, tap to detail)
- Stale-while-revalidate strategy: paints the cached snapshot instantly, then refreshes
- Background prefetch warms the Home cache on app start

#### Catalog
- Product grid: 2-column layout, pull-to-refresh, loading/error states
- Search bar with text input
- Search history persisted locally (recent searches surface for autocomplete)
- Filters: category chips, condition chips, price sort (low/high), multi-filter bottom sheet with "clear all"
- Filter selection persisted across sessions
- Trending categories sorted to the top
- Location-based "Near you" section: products in the user's current campus building / nearby buildings (via GPS), with a freshness indicator (cached vs. live location)

#### Product Detail
- Full product info: hero image, title, price, condition, description, building location
- Seller info: name, major, avatar; tap navigates to Seller Profile
- Owner-only badges: view count + favorites count visible only to the product owner
- Automatic view registration: registered ONLY when a non-owner opens the product (offline view events are queued and flushed on reconnect)
- Favorite toggle (heart icon, optimistic update with rollback on error)
- Buy Now: opens the payment flow (only enabled when online)
- Offline: shows cached product info with a banner explaining checkout is unavailable

#### Post an Item
- Photo capture: camera or gallery, preview, remove (drafts persisted on disk so they survive app crashes / restarts)
- Form: title, description, category autocomplete, condition chips, building location autocomplete, price
- "Post as": choose between Personal Profile or one of the user's Stores (last choice remembered for next post)
- Full validation: required fields and character limits enforced
- Auto-navigate back to Home on successful submission
- Offline support: form is fully usable offline; on POST without internet the draft is queued (with images) and auto-published when WiFi returns

#### Favorites
- Dedicated bottom-nav tab
- Grid of favorited products (cached locally for instant offline display)
- Optimistic add/remove with backend sync; rolls back if the API call fails

#### Payments
- Complete Payment screen: receipt/screenshot upload from gallery, delivery option (pickup / other)
- Order creation against the backend, then receipt upload tied to the order
- Local copy of every receipt archived for the buyer's records
- Order Success screen on completion

#### Profile
- Profile display: avatar, name, major, email
- My listings grid: 2-column, tap to detail
- Edit Profile: first/last name, major, phone number, optional password change, avatar upload from gallery (multipart upload)
- Settings screen (via gear icon)
- Delete listing: confirmation dialog, auto-removes from list
- Logout (resets every ViewModel + clears tokens, Hive boxes, draft files, and prefs)

#### Settings
- Theme picker: Auto / Light / Dark (persisted)
- Edit Profile shortcut
- Manage listings (delete from here as well)
- Logout

#### Navigation
- Bottom nav bar: 5 tabs: Home, Catalog, Post, Favorites, Profile
- Post tab opens as a full-screen modal dialog (returns to Home on success)
- IndexedStack preserves state across tab switches

#### Connectivity & Offline (cross-cutting)
- Offline banner shown automatically when no network
- Recently viewed products + trending categories stay browsable offline
- Catalog filters work over the local cache when offline
- Buy Now and payment flow blocked offline (critical transaction)
- Product creation queued offline; auto-publishes on reconnect with user-facing confirmation SnackBar
- Reconnect listener also flushes queued analytics view events

#### Core Services
- **API Service:** auth, products, profile, image/avatar/receipt upload, trending, stats, favorites, stores, orders endpoints
- **Storage Service:** secure token persistence (iOS Keychain / Android EncryptedSharedPreferences)
- **Hive Service:** favorites box, recent product stats, pending posts queue, pending views queue, user cache, home snapshot
- **LocalDb Service (sqflite):** listings table, recent_views, search_history
- **File Storage Service:** post drafts, pending-post images per draft, payment proofs archive
- **Preferences Service:** theme, onboarding completed, last catalog filters, default store, last known location
- **Location Service:** GPS permission handling, campus boundary check, nearest building + nearby buildings calculation, with cached fallback
- **Image Picker:** camera/gallery with compression
- **Connectivity ViewModel:** app-wide online/offline state via `connectivity_plus`
- **Prefetch Service:** background warm-up of Home / Catalog caches
- **Queue Event Bus:** app-wide stream for offline-sync notifications

#### Design
- Context-aware theme: defaults to Auto (light 6 AM–6 PM, dark 6 PM–6 AM); user can override to Light or Dark in Settings
- Custom color scheme: gold/olive accents, Plus Jakarta Sans font, Material 3
- Consistent feedback: loading spinners, inline validation errors, snackbars, pull-to-refresh, offline banner

#### Technical / Architectural Features
- RESTful API integration (NestJS backend)
- MVVM architecture (Provider + ChangeNotifier)
- Layered local storage (Secure Storage / SharedPreferences / Hive / SQLite / FileSystem)
- Three-tier caching (LRU memory cache → image disk cache → network)
- Multi-threading: `Future` / `Future` + handler / `async`/`await` / `Stream` / `Isolate` (via `compute`)
- Write-behind queues for offline post creation and analytics view events
- Stream-based event bus for cross-screen offline-sync notifications
- Optimistic UI with rollback (favorites add/remove)
- Stale-while-revalidate caching on Home and Favorites screens


---

## 3. Sprint 4 Features by Platform

### 3.1 Flutter Subgroup

| Feature | Description | Responsible member | Requirement covered | 
|---|---|---|---|
| Edit Product | Allows sellers to update their existing listings directly from their profile grid (pencil icon overlay) or from the product detail screen ("Edit Listing" button). The edit form mirrors the post-creation design and pre-populates all fields from the original listing. On save, a multipart PATCH request is built using a two-phase async pattern (setup with async/await, submission with .then()/.catchError()) in ApiService.updatePost. If the request fails due to no connectivity, the edit is persisted to a dedicated SQLite table (pending_edits) using INSERT OR REPLACE for automatic deduplication, the screen pops immediately with status queued so the seller is never blocked, and the edit is retried automatically when connectivity is restored via _flushAllQueues(). On a successful edit, the in-memory LRU cache (listingDetailCache) and the SQLite listings table are updated with the new values, and if the seller replaced the photo, the old image bytes are explicitly evicted from the AndesHubImageCacheManager disk cache so stale images are never served again. | Sofia | Multi-threading (Future async/await + Future handler combo); Local Storage – Relational DB / SQLite (pending_edits table); Eventual Connectivity (offline queue with auto-flush on reconnect); Caching - LRU in-memory cache + Network Image Cache disk eviction | 
|Chat|It allows buyers and sellers to chat before finalizing a purchase via a direct in-app chat. This feature offers a new view accessible through a new icon in the main navigation bar. It includes caching for fast loading of recent messages and local SQLite storage to view all chats offline. The feature implements multithreading by asynchronously loading chat list information even before opening a chat for faster responses. The eventual connectivity strategies not only allow viewing chats offline but also sending offline messages, which are held until a connection is established to confirm delivery.| Nicolas Murillo | Multi-threading (async function); Local Storage – Relational DB / SQLite (chats table); Eventual Connectivity (Messages sended withouth connection); Caching - LRU in-memory cache |

### 3.2 Kotlin Subgroup

| Feature | Description | Responsible member | Requirement covered |
|---|---|---|---|
| Edit Product | Allows sellers to edit their own published products. The screen is pre-filled with current product data and validates all fields before saving. When opening the screen, product data and user stores are loaded simultaneously using two parallel async(Dispatchers.IO) coroutines. If the user exits without saving, changes are automatically saved as a local JSON draft and restored when returning to edit. Includes offline banner when there is no internet connection. | María Juliana Ballesteros | New feature - Sprint 4 view, Multithreading strategy, Local storage strategy, Eventual connectivity |
| Recently Viewed / Recently Added Toggle | A toggle in the Home screen that allows users to switch between recently added products and recently viewed products. Recently viewed products are loaded from Room and cached in an LRU cache for fast access. | María Juliana Ballesteros | Caching strategy | 
| Product Interaction Notification Settings | Allows sellers to enable or disable local notifications for new views and favorites on their products. Preferences are saved in DataStore and synced with the backend. A WorkManager periodic worker runs every 15 minutes, fetching product stats in parallel using async/await with Dispatchers.IO, and fires a local notification if activity has increased. Works fully offline, toggles save locally and the worker retries automatically on reconnect. | Santiago Pineda | New feature - Sprint 4 view, Multithreading strategy, Local storage strategy, Eventual connectivity | 
| Product Drafts Manager | Allows sellers to manage multiple product drafts from the MyDraftsScreen. Users can view saved drafts, continue editing them, delete unfinished posts, and enable automatic synchronization when connectivity is available. Drafts are stored locally, allowing users to prepare product posts offline without losing progress. Draft loading and synchronization are handled using background tasks/coroutines to avoid blocking the UI. | Ximena lopez | New feature - Sprint 4 view, Multithreading strategy, Local storage strategy, Eventual connectivity | |

---

## 4. New Views Implemented

> The sprint requires X new views in total, where X is the number of team members. The total is counted across both platforms: platform A + platform B = X.

### 4.1 Flutter Views

| View | Description | Related feature | Responsible member | Evidence |
|---|---|---|---|---|
| Edit Listing Screen | Form screen that mirrors the post-creation design with all fields pre-populated from the existing listing (title, description, category, building location, price, condition). Includes a photo section with three states: new locally-picked image, existing network image with a "Change Photo" overlay, and an empty placeholder. Accessible via a pencil icon overlay on each card in the seller's profile grid and via an "Edit Listing" button in the product detail screen. On save, navigates back immediately whether the request succeeded or was queued offline. | Edit Product | Sofia Rozo| <img width="1000" alt="image" src="https://github.com/user-attachments/assets/9396632e-783b-45e9-8df2-5ef99eb061c1" /> <img width="1000" alt="image" src="https://github.com/user-attachments/assets/68509e8e-2518-45f3-b7b4-09d03587925d" />|
|Chat View|In this view, sellers and buyers can get in touch by sending text messagges. The new vieww is accesible via the main navbar showing a list of chats available and then showing all the messages in the selected chat. It is Possible to start a new chat with a seller via the product detail view|Chat Feature|Nicolás Murillo| <img alt="image" src="https://github.com/user-attachments/assets/02625f02-d24a-4292-8d57-1c4823dd20b3" /> <img alt="image" src="https://github.com/user-attachments/assets/bd58a7b2-6c44-433d-ab9e-b7b1e32a075d" />|


### 4.2 Kotlin Views

| View | Description | Related feature | Responsible member | Evidence |
|---|---|---|---|---|
| EditProductScreen | Screen that allows sellers to edit their own published products. It is pre-filled with the current product data and includes form validation for title, description and price. Shows an offline banner when there is no internet connection and disables the save button. Automatically saves a local draft when the user exits without saving, and restores it when returning. | Edit Product | María Juliana Ballesteros | <img width="1000" alt="Screenshot_2026-05-22-23-43-53-074_com andeshub" src="https://github.com/user-attachments/assets/112c9d02-6b7b-4adf-9f81-f5b1f2da51fd" />|
| MyDraftScreen | Screen that allows sellers to manage multiple saved product drafts. Users can view their unfinished product posts, continue editing a selected draft, delete drafts, and publish them once the product information is complete. The drafts are stored locally, supporting offline usage and preventing users from losing partially completed product posts. | Product Drafts Manager | Ximena Lopez | <img width="1000" alt="MyDraftScreen" src="https://github.com/user-attachments/assets/ad5d1558-9510-4696-8afa-2b3a4f022578" /> | 
| NotificationSettings | A floating dialog that allows sellers to enable or disable local notifications for new views and favorites on their products. Contains two toggle switches with icons, reads and writes preferences using DataStore, and syncs changes with the backend when online. | Product Activity Notification Settings | Santiago Pineda | <img width="1000" alt="WhatsApp Image 2026-05-23 at 12 25 51 AM" src="https://github.com/user-attachments/assets/90005279-a0f7-4a30-93f1-a837f457f085" /> |


---

## 5. Business Questions

> The Wiki must specify the Business Questions for this sprint and differentiate Sprint 2, Sprint 3, and Sprint 4 BQs. Sprint 4 BQs must be different from the previous ones.

### 5.1 Business Question Types Reference

| Type | Name | Purpose |
| --- | --- | --- |
| 1 | App's telemetry | Questions related to crashes, bugs, performance, stability issues, device-related statistics, and app monitoring. |
| 2 | Direct user experience improvement | Questions whose answers are shown directly to the user in the app/device to improve daily usage or interaction. |
| 3 | Features analysis | Questions that help the business decide whether to add, remove, update, or redesign a feature. |
| 4 | Benefits from data | Questions that help the business understand how to obtain value from its data, including possible benefits involving third parties. |
| * | Mixed type | Questions that answer more than one topic from the previous types. |

### 5.2 Sprint 2 Business Questions

#### Flutter

| # | Type | Business question | Implemented by | Rationale |
| --- | --- | --- | --- | --- |
| 1 | 2 | Which categories are currently trending based on recent searches? | Sofia Rozo | Knowing which categories buyers search most frequently allows sellers to prioritize what they list and helps the platform surface relevant content, increasing the likelihood of a successful transaction. |
| 2 | 2 | For a posted product, in the seller view, how many total views has it received? | Sofia Rozo | View count gives sellers a direct signal of their listing's visibility. If a product has many views but no buyers, the seller can adjust the price or description; if it has few views, they know discoverability is the problem. |
| 3 | 2 | How many users have saved one of your posted products as a favorite? | Nicolás Murillo | Knowing how many users have saved your products in favorites gives the user an idea of how likely it is that the product can be sold in the future, providing a better experience by reducing user uncertainty. |

#### Kotlin

| # | Type | Business question | Implemented by | Rationale |
| --- | --- | --- | --- | --- |
| 1 | 2 | For a user who has posted a product, how many minutes have passed since the last interaction with that product? | Santiago Pineda | This metric allows sellers to understand how recently users have interacted with their products. A recent interaction indicates active interest, while longer inactivity may suggest the need to update or promote the listing. |
| 2 | 2 | For a posted product, in the seller view, how many total views has it received? | Ximena Lopez | This metric helps sellers evaluate the visibility and reach of their products. A higher number of views indicates greater exposure, allowing sellers to assess product attractiveness and adjust pricing or descriptions accordingly. |
| 3 | 2 | Which categories are currently trending based on recent searches? | Ximena Lopez | This insight allows users to identify which categories are currently popular based on recent search activity. It improves product discovery and helps both buyers and sellers focus on high-demand categories. |
| 4 | 2 | How many users have saved one of your posted products as a favorite? | María Juliana Ballesteros | By showing this count to sellers directly on the product detail screen, they can identify which listings generate the most engagement and make informed decisions about pricing or promotion. |

### 5.3 Sprint 3 Business Questions

#### Flutter

| # | Type | Business question | Implemented by | Rationale |
| --- | --- | --- | --- | --- |
| 1 | 3 | What percentage of completed transactions select on-campus pickup versus home delivery? | Sofia Rozo | To analyze the preferred delivery methods of the university community, allowing the app to optimize on-campus meeting point suggestions and determine if the platform is primarily serving local campus needs or broader commercial transactions. |
| 2 | * (1 & 4) | How do the amounts of each purchase behave according to the categories? | Nicolás Murillo | Combines Type 1 to track telemetry data on money spent in the app and Type 4 to benefit from data that discriminates and compares earnings in different categories to properly focus future efforts. |

#### Kotlin

| # | Type | Business question | Implemented by | Rationale |
| --- | --- | --- | --- | --- |
| 1 | 3 | What percentage of product visits come from Home vs Catalog vs Favorites? | Ximena Lopez | To understand which section of the app most effectively drives product discovery and user engagement. By comparing visits coming from Home, Catalog, and Favorites, the team can optimize navigation design, prioritize high-performing entry points, and improve the overall marketplace experience for university students. |
| 2 | 3 | What percentage of purchases come from products that were previously saved as favorites? | María Juliana Ballesteros | To analyze whether the favorites feature effectively drives purchasing decisions among university students, allowing the app to optimize the discovery experience and determine if saving a product to favorites is a meaningful step in the buying journey or simply a passive browsing behavior. |
| 3 | 3 | What is the ratio of NFC logins versus standard email/password logins? | Santiago Pineda | To understand how students prefer to authenticate in the app, allowing the team to evaluate the adoption of the NFC feature and determine whether investing further in hardware-based authentication is worthwhile. |

### 5.4 Sprint 4 Business Questions

#### Flutter

| # | Type | Business question | Implemented by | Rationale |
| --- | --- | --- | --- | --- |
| 1 | 3 | What percentage of sellers edit their products after publishing them? | Sofia Rozo | Helps to analyze how frequently sellers use the edit feature to update their listings, allowing the platform to understand if sellers are actively managing their products and whether the edit functionality is adding value to the marketplace. |
| 2 | 4 | Which are the categories whose products have been marked most times as favorites? | Nicolás Murillo | This question helps to identify which are the caterogries whose people is more interested in and have intentios of buying later. We can take benefit of this data by focusing efforts on incentivating students to post more products of the post popular categories according to the favorites of the users. |

#### Kotlin

| # | Type | Business question | Implemented by | Rationale |
| --- | --- | --- | --- | --- |
| 1 | 3 | What percentage of the product drafts created is published? | Ximena Lopez | This business question helps AndesHub understand seller engagement and the effectiveness of the product creation flow. By analyzing how many drafts are eventually published, the app can identify whether users are successfully completing the selling process or abandoning drafts before publication. This information can be used to improve the user experience, reduce friction during product creation, and optimize future marketplace features. |
| 2 | 3 | What percentage of sellers edit their products after publishing them? | María Juliana Ballesteros | Helps to analyze how frequently sellers use the edit feature to update their listings, allowing the platform to understand if sellers are actively managing their products and whether the edit functionality is adding value to the marketplace. |
| 3 | 3 | What percentage of sellers have notifications enabled for product activity (views vs favorites)? | Santiago Pineda | This business question helps AndesHub understand the adoption rate of the notification feature among sellers. By analyzing how many sellers have view and favorite notifications enabled, the platform can evaluate whether the feature is adding value and decide whether to invest further in notification-based engagement strategies or redesign the feature to increase adoption. |

---

## 6. Eventual Connectivity Strategy

> Every functionality in the apps must have its corresponding eventual connectivity strategy implemented.

### 6.1 Flutter Eventual Connectivity Strategy

| Functionality | Online behavior | Offline behavior | Synchronization behavior |
|---|---|---|---|
| Edit Product | The seller fills the edit form and taps "Save Changes". EditPostViewModel.updatePost() builds a multipart PATCH request and sends it to the backend. On success, the LRU cache and the local SQLite listings table are updated immediately, the ProductPosted event is emitted so every listing grid refreshes, and the screen pops back. The whole thing feels instant. | Before even attempting the request, the View reads ConnectivityViewModel.isOffline and forwards the flag to the ViewModel. If offline, the ViewModel skips the HTTP call entirely, no spinner, no waiting for a timeout, and writes all six edited fields plus the new image path (if any) into the pending_edits SQLite table using INSERT OR REPLACE, so if the seller edits the same product several times offline only the latest version is kept. The status becomes queued, the screen pops back instantly, and a global teal SnackBar tells the seller: "No connection, your changes were saved. We'll apply them when you're back online." The seller is never blocked, never sees a red error, and never sees a stuck spinner.| When the device regains internet, _NetworkSyncListener detects the offline→online transition and calls _flushAllQueues(), which invokes ApiService.flushPendingEdits(). The queue is read oldest-first; for each row the PATCH is retried, re-attaching the locally-picked image if it still exists on disk (text-only edits go through if the OS purged the temp file). On success the row is deleted from SQLite, the LRU cache is refreshed with the updated listing, and ProductPosted is emitted so Home, Catalog and Profile grids reload automatically. A confirmation SnackBar appears: "1 pending edit was applied." If the network drops again mid-flush, the loop breaks and the remaining rows stay in the queue for the next reconnect cycle.| 
|Chat|The recent messages are loaded from cache first, then the app makes an API call to have the messages according to the web and update the view if necessary|The last messages are loaded from caché, the older messages are loaded from local storage. If a user sends a message, the system saves the message and waits until the conection is restored to send it|When the conection is restored the data is pulled from the web and updated in the UI if necessary, the events that identify a restored conection triggers the API call of sending the msessage.|

- Evidence - Edit Product:

<img width="300" src="https://github.com/user-attachments/assets/58a0f6bb-f9bf-4ddc-9abd-668ab62597fd" /> <img width="300" src="https://github.com/user-attachments/assets/42a8b192-e129-4921-a96c-284d7b8574f5" />

- Evidence - Chat

<img  width="300" alt="image" src="https://github.com/user-attachments/assets/c4146787-2b5f-4352-b540-554b68351b7f" />

<img  width="300" alt="image" src="https://github.com/user-attachments/assets/9ccd926e-c0a1-4ea0-b8cc-207e303e64f4" />



### 6.2 Kotlin Eventual Connectivity Strategy

| Functionality | Online behavior | Offline behavior | Synchronization behavior | Evidence |
|---|---|---|---|---|
| Draft Creation (Post Screen) | The draft is saved in Room and an analytics event (recordDraftCreated) is recorded on the server. | The draft and its processed image are saved in Room and internal storage. No error is shown to the user. | Drafts remain in a pending state until the user decides to sync them or a network is detected. | <img width="1200" alt="image" src="https://github.com/user-attachments/assets/fa9f6fd3-6572-45db-a8d9-165fa4f69833" /> |
| Manual Draft Synchronization | By pressing the synchronization button, the app validates the connection. If it is stable, it uploads the data and the (optimized) image immediately to the server. | If there is no network, the button marks the draft with a visual state of "Ready to sync" (isReadyToSync = true). The draft remains safe in Room without attempting failed uploads that waste battery. | Manual and Reactive: The user activates the synchronization 'trigger.' If there is internet at that moment, triggerSync() is executed. If not, the app stays on hold and, upon detecting signal recovery (via ConnectivityManager), automatically processes all drafts previously marked by the user. | <img width="10000" alt="image" src="https://github.com/user-attachments/assets/6f72134a-aadb-4610-8a10-d2a907c3da20" />|
| Edit Product Draft | When the user edits a product and saves successfully, the changes are sent to the backend immediately. | If there is no internet connection, the edit button is disabled and a banner is shown explaining that changes cannot be saved without connection. The draft of the current edits is saved locally as a JSON file so the user does not lose their changes. | When the connection is restored, the user can save the changes normally. The local draft is cleared automatically upon successful save. | <img width="10000" alt="EditProductScreen" src="https://github.com/user-attachments/assets/8c66e58c-8f3a-4e01-a03b-e77ee29faa8a" /> |
| Notification Settings | Toggles are saved to DataStore and synced with the backend via PATCH /users/me/notification-preferences. | Toggles are saved to DataStore locally. The backend sync is skipped silently with no error shown to the user. | When connection is restored, the next toggle change automatically syncs with the backend. The WorkManager worker retries automatically when network is available. | <img width="10000" alt="WhatsApp Image 2026-05-23 at 12 37 03 AM" src="https://github.com/user-attachments/assets/81e79e02-f01b-4ba7-b31b-968e1c31c5fc" /> |


---

## 7. Local Storage Strategy

> At least one new feature must implement a local storage strategy per mobile app.

### 7.1 Flutter Local Storage Strategy

| Feature | Data stored locally | Purpose | Technology used | Evidence |
|---|---|---|---|---|
| Edit Product | All six listing fields (title, description, category, building location, price, condition) and the local file path of a replacement image if the seller picked one (image_path TEXT, nullable). Each row is keyed by product_id TEXT PRIMARY KEY with a queued_at timestamp for oldest-first flush ordering. | Preserve the seller's edit intent when the PATCH request fails due to no connectivity, so the change can be retried automatically on reconnect without the seller having to re-fill the form. product_id as PRIMARY KEY guarantees that editing the same product multiple times offline collapses to a single row, only the latest intent is kept via INSERT OR REPLACE. | SQLite via sqflite, a new pending_edits table added to the existing LocalDbService database (andeshub.db, schema v2). SQLite was chosen over Hive because the deduplication-by-key constraint (PRIMARY KEY + ON CONFLICT REPLACE) is a relational guarantee that cannot be expressed cleanly in a key-value store. | local_db_service.dart, edit_post_viewmodel.dart |

| Chat| Chat metadata (chat_id TEXT PRIMARY KEY, last_message) and locally cached messages linked by chat_id. Pending outgoing messages are stored with a temporary local_id and sync status. | Keep conversations available offline. Using chat_id as PRIMARY KEY ensures that cached chat state is updated instead of duplicated. | SQLite via sqflite using a local chats table and related messages table inside andeshub.db. SQLite was selected because relational links between chats and messages, along with conflict handling and indexed queries, provide more reliable synchronization than a simple key-value store. | local_db_service.dart, chat_room_view.dart, chat_viewmodel.dart|


- Edit Product Local Storage Evidences

This method defines the pending_edits table schema inside the existing SQLite database. The most important design decision is product_id TEXT PRIMARY KEY, by making the product ID the primary key, SQLite automatically enforces that there can only be one pending edit per product at a time. If the seller edits the same product twice while offline, the second edit simply replaces the first one via INSERT OR REPLACE, so only the latest intent is ever sent to the server. The image_path column is nullable because the seller may edit only the text fields without changing the photo. SQLite was chosen over Hive specifically because this deduplication guarantee requires a relational constraint. Hive has no concept of unique keys with conflict resolution.

<img width="727" height="439" alt="image" src="https://github.com/user-attachments/assets/4b76dfaa-a8bf-4f0b-8b6e-9f850b5804a8" />

This method is called inside the catch block of updatePost(), meaning it only runs when the network request failed completely. It takes all six edited fields plus the image file path and writes them to the pending_edits table by calling LocalDbService.insertPendingEdit(). It also emits an EditQueued event on the QueueEventBus so the rest of the app knows an edit is waiting. The key decision here is storing the image as a file path string rather than the actual image bytes, the file already exists on disk from when the seller picked it, so there is no need to duplicate it in the database.

<img width="723" height="599" alt="image" src="https://github.com/user-attachments/assets/9e548e4b-d9e0-4b1a-9b0e-95eebc26e120" />


- Chat Local Storage Evidence

The ChatViewModel constructor is where local storage becomes the primary data source, it runs synchronously before any network calls.

<img width="620" height="309" alt="image" src="https://github.com/user-attachments/assets/a0033a8e-ae0f-4b54-8019-1d4549a7a2b5" />


### 7.2 Kotlin Local Storage Strategy

| Feature | Data stored locally | Purpose | Technology used | Evidence |
|---|---|---|---|---|
| Intelligent Draft & Media Manager | Product metadata (title, description, price, category, location, sync status) and processed image files/thumbnails. | To ensure data persistence for unfinished work, implement a data retention policy (limit of 10 items) to manage disk space, and provide high-performance UI loading. | Room Database (Metadata), Internal Storage (Binary images), and LruCache (Memory thumbnails). | ProductDraftEntity.kt, ProductDraftDao.kt (retention logic), and DraftImageCache.kt. |
| Notification Preferences & Product Activity Counts | User notification toggle preferences (notify_views, notify_favorites) and last known view/favorite counts per product (stored as JSON maps). | To persist notification settings across sessions and enable the WorkManager to compare current activity counts against previous ones to detect new interactions. | DataStore (Preferences) | NotificationPreferences.kt |
| Edit Product Draft | Product edit data including title, description, price, category, location and condition, stored as a JSON file named edit_product_draft_{productId}.json in internal storage | To ensure that unsaved changes are not lost when the user exits the edit screen without saving. When the user returns to edit the same product, the fields are automatically pre-filled with the saved draft. The draft is cleared when changes are saved successfully. | Internal Storage (JSON file) | EditProductLogger.kt EditProductScreen.kt |

---

## 8. Multi-threading / Concurrency Strategy

> At least one new feature must implement a multi-threading or concurrency strategy per mobile app, and this functionality has to exist in both platforms.

### 8.1 Flutter Concurrency Strategy

| Feature | Concurrency strategy | Reason for using it | Evidence |
|---|---|---|---|
| Edit Product | Two-phase Future composition: setup phase with async/await (sequential, each step depends on the previous) + submit phase with .then()/.catchError() (handler-chained stream processing). Both phases run on the same Dart event loop thread without blocking the UI isolate. | The method has two structurally different phases that call for different async styles. The setup phase (getAccessToken() → build MultipartRequest → MultipartFile.fromPath()) is strictly sequential, if the token fetch fails there is no point building the request, so async/await makes each dependency explicit and bails out early on the first failure. The submit phase (request.send()) returns a StreamedResponse whose body must be consumed asynchronously from a stream; chaining .then()/.catchError() keeps the success path and the error path visually separated and lets .catchError re-throw so EditPostViewModel can distinguish a server rejection (null return) from a network failure (throw → queue the edit offline). Using only async/await for both phases would have been 5 pts; the explicit two-phase combo is 10 pts. Isolates were not used because the PATCH response is a single small JSON object, the overhead of spawning an isolate outweighs the benefit. compute() is already used in the project where it matters (parsing large product lists in parseListings). | api_service.dart, edit_post_viewmodel.dart |
| Chat | Synchronous Hive read in constructor + fire-and-forget Future.delayed warm-up. The constructor calls HiveService.getChatConversations() synchronously (no await, no async) and sets _convStatus = ChatStatus.loaded before the first frame. In parallel, PrefetchService.warmChatCaches() fires 3 s after main() with Future.delayed + .then()/.catchError(), fetching from the API and writing back to Hive without blocking the UI isolate. | Two phases with different constraints: the paint phase must be instant (zero latency) so it cannot touch the network at all, synchronous Hive access is the only option. The refresh phase has no deadline and must not block startup, so a detached Future chain (no await in main) is correct; if it fails the cached data is still shown. Using async/await in main() for the warm-up would delay runApp. Using FutureBuilder in the view would show a spinner on every cold-start even when cache exists. | chat_viewmodel.dart constructor (lines 34–46), prefetch_service.dart warmChatCaches() |



- Evidence for Edit Product:

When the seller taps "Save Changes", the app needs to do several things before it can send the request: get the authentication token, build the HTTP request, add the form fields, and attach the photo if the seller changed it. These steps must happen one at a time and in order, you cannot attach a photo before building the request, and you cannot build the request before having the token. async/await is used here because it makes that sequential dependency explicit and safe: if any step fails, the code stops immediately and never reaches the next line.

<img width="771" height="772" alt="image" src="https://github.com/user-attachments/assets/43af8105-4dbf-4f0f-987e-ba653a424c62" />

Once the request is ready, it gets sent to the server. The server's response comes back as a stream, not a simple value, so instead of waiting for it with await, the code uses .then() to say "when the response arrives, read it and return the updated listing" and .catchError() to say "if the network dies before it arrives, throw the error up to whoever called this." That throw is intentional because it is what allows the ViewModel to know the difference between the server saying no (returns null) and the network being completely unreachable (throws), so it can decide whether to save the edit offline.

<img width="743" height="881" alt="image" src="https://github.com/user-attachments/assets/ab07fffb-4d13-44b9-b555-28dbf30fc5e6" />

Now, EditPostViewModel.updatePost() is the one who calls ApiService.updatePost() and decides what to do with the result. There are three possible outcomes: if everything went well, the listing gets updated in the caches and the screen closes. If the server responded but rejected the edit, an error message is shown. If the network was completely unreachable, the edit gets saved locally to SQLite so it can be retried automatically when the connection comes back. That third case only works because ApiService was designed to throw the error instead of silently ignoring it, without that, the ViewModel would never know the network failed and the edit would be lost.

A portion of Try:

<img width="758" height="557" alt="image" src="https://github.com/user-attachments/assets/5bdb8708-054a-4b54-b4e0-c396d0e26822" />

A portion of Catch:
<img width="807" height="616" alt="image" src="https://github.com/user-attachments/assets/6f953018-abeb-46c2-8202-313419fb9f28" />

- Evidence for chat 

<img width="655" height="382" alt="image" src="https://github.com/user-attachments/assets/70261f6f-42c3-4fa1-939f-6d63407eeca1" />

Chat constructor and prfetch_service.dart are in charge of get conversations in an async way

### 8.2 Kotlin Concurrency Strategy

| Feature | Concurrency strategy | Reason for using it | Evidence |
|---|---|---|---|
| Product Interaction Notification Settings | WorkManager CoroutineWorker with parallel async/await using Dispatchers.IO. For each seller product, two async coroutines are launched simultaneously, one fetching view stats (GET /products/:id/stats) and one fetching favorites count (GET /products/:id/favorites/count), and both are awaited before comparing with stored counts. DataStore reads and writes also run on Dispatchers.IO via viewModelScope.launch. | Network calls and DataStore operations are blocking I/O tasks that must not run on the main thread. Parallelizing the two API calls per product reduces total worker execution time significantly compared to sequential calls. WorkManager ensures the worker runs on a background thread automatically and retries on failure. | ProductActivityWorker.kt , NotificationPreferences.kt|
| Intelligent Draft & Media Manager (Multi-Drafts) | Structured Concurrency with Parallel Dispatchers. Uses coroutineScope to manage child tasks. It launches a parallel background task using async(Dispatchers.Default) for heavy image processing, while coordinating the result via await() before switching to Dispatchers.IO for Room persistence. | Image compression and thumbnail generation are CPU-bound tasks that would cause "jank" or freeze the UI if run on the Main thread. Parallelizing the image processing job while the draft metadata is being prepared reduces overall execution time and ensures a smooth, non-blocking user experience. | ProductRepository.kt (method saveDraftAdvanced), ProductViewModel.kt |
| Edit Product Parallel Load | Structured concurrency with parallel coroutines using async(Dispatchers.IO). When the user opens the Edit Product screen, two async coroutines are launched simultaneously, one loading the current product data from Room and one loading the user's stores from the API, and both are awaited before updating the UI on the Main thread using withContext(Dispatchers.Main). | Network and database calls are blocking I/O tasks that must not run on the main thread. Parallelizing the two data loads reduces the time the user waits for the screen to be ready, compared to loading them sequentially. | ProductViewModel.kt (method loadEditInitData()) with two async(Dispatchers.IO) blocks running in parallel. |

Evidence for Product Interaction Notification Settings:

- ProductActivityWorker.kt
<img width="1335" height="428" alt="image" src="https://github.com/user-attachments/assets/f33ddbcc-6eca-48ae-8c9c-db74a88f6419" />

- NotificationPreferences.kt
<img width="1077" height="478" alt="image" src="https://github.com/user-attachments/assets/8387cd5f-6eea-4e0b-80f5-41369bcbcd83" />

- ProductRepository.kt
<img width="822" height="461" alt="image" src="https://github.com/user-attachments/assets/3c2d6f9e-53d4-490c-8c85-662d4e58b314" />

This fragment runs the image processing task using async(Dispatchers.Default). This dispatcher is used for CPU-related work, such as preparing or compressing an image before saving it locally.

By using async, the image task can run in parallel while the rest of the draft saving logic continues. This prevents the UI from freezing when the user saves a draft with an image.

<img width="737" height="154" alt="image" src="https://github.com/user-attachments/assets/d79dfdc8-2acb-401f-9e1c-52df45b5e9c4" />

This fragment saves the draft into the local database using Dispatchers.IO. Database operations are input/output tasks, so they should not run on the main thread.

The method insertWithLimit(draft, limit = 10) also works as a local storage strategy because it keeps a maximum of 10 drafts stored locally. This prevents unlimited local storage growth.



## 9. Caching Strategy

> At least one new feature must implement a caching strategy per mobile app. In groups of 5, this new feature may be implemented only in one platform.

### 9.1 Flutter Caching Strategy

| Feature | Cached data | Cache usage | Cache invalidation/update strategy | Evidence |
|---|---|---|---|---|
| Edit Product | Two layers: (1) the updated Listing object (title, description, category, building location, price, condition, image URLs, seller info) stored in the in-memory LRU cache keyed by product ID; (2) the same listing persisted to the SQLite listings table for offline access; (3) the old image's raw bytes stored on disk by CachedNetworkImage. | When the seller or any other user opens the product detail screen after an edit, the app hits the LRU cache first and gets the updated data instantly without making a network request. When browsing offline, the SQLite cache serves the updated listing with the new values. CachedNetworkImage serves image bytes from disk so the photo renders without downloading it again. | When an edit succeeds, the stale LRU entry is replaced immediately via listingDetailCache.put(id, updatedListing). The SQLite row is updated via LocalDbService.upsertListings([updatedListing]). If the seller replaced the photo, the old image URL's bytes are explicitly evicted from the disk cache via AndesHubImageCacheManager.instance.removeFile(oldUrl), without this, the device would keep showing the old photo even though the URL in the LRU already points to the new one. The new image URL caches itself automatically the first time any CachedNetworkImage widget renders it. | edit_post_viewmodel.dart, api_service.dart, local_db_service.dart, image_cache_manager.dart |
| Chat |Three Hive layers: (1) a full list of conversations with a preview of the latest message, keyed 'all'; (2) up to 100 messages per conversation, keyed by conversation_id; (3) an offline outbox for pending messages, keyed by temp_id. All of these are Hive boxes opened in main() and available synchronously throughout the app. | When the chats tab is opened, ChatViewModel() reads the conversations from Hive in its constructor (without await) and sets _convStatus = ChatStatus.loaded—the UI never shows a spinner if there is a cache. When a room is opened, openRoom() reads the messages from Hive and calls notifyListeners() before making the HTTP call, rendering the local history in the same frame. PrefetchService.warmChatCaches() preloads the conversations into Hive 3 seconds after startup, even if the user never opens the tab. | Conversations: These are completely overwritten (putChatConversations) each time the API returns a fresh list, and also after each successful sendMessage (to update the preview). Messages: putChatMessages trims the 100 most recent messages before saving—it never grows indefinitely. The cache is updated with the API response in openRoom without deleting the previous entry; it simply overwrites it. Outbox: Each entry is removed individually (removePendingChatMessage(tempId)) only when the server confirms delivery in flushPendingMessages(), guaranteeing exactly-once removal under retries. Wipe: All three boxes are included in HiveService.wipeUserScoped(), which is called on logout. | hive_service.dart, chat_viewmodel.dart, prefetch_service.dart

- Evidence for Post Product:

After the server confirms the edit was saved, three things happen in sequence. First, the updated listing is placed into the in-memory LRU cache so that the next time anyone opens that product's detail screen, the app already has the new data in RAM and does not need to make a network request. Second, the same updated listing is written to the local SQLite database so that if the seller browses their own products without internet, they see the new title, price, and description instead of the old ones. Third, if the seller replaced the photo, the old image's bytes are deleted from the disk cache, this is necessary because CachedNetworkImage stores images on disk by URL, and the old URL's file would still be there serving the wrong photo even though the listing now points to a new one. All three updates happen together so the app never shows a mix of old and new data across different screens.

<img width="674" height="502" alt="image" src="https://github.com/user-attachments/assets/4d95efa6-99b3-4fa3-a123-5566a3ef55d8" />

The LRU cache is built on a LinkedHashMap, which is a map that remembers the order in which items were inserted or last accessed. Every time an item is read, it gets moved to the end of the map. Every time a new item is added and the cache is full, the item at the front, the one that has not been used for the longest time, is removed to make space. This means the 30 most recently viewed listings always stay in memory, and listings nobody has looked at recently are quietly dropped. The size of 30 was chosen because each listing object is roughly 2 KB, so 30 listings use about 60 KB of RAM, enough to cover a normal browsing session without putting pressure on the device's memory.

<img width="526" height="339" alt="image" src="https://github.com/user-attachments/assets/2b40eb64-bc28-466d-b6b9-e8d8082b1afc" />

This method saves a list of listings to the local SQLite database. The key decision is using ConflictAlgorithm.replace, which means if a listing with the same ID already exists in the database, it gets completely replaced with the new version instead of throwing an error or being ignored. This is what makes it an "upsert", insert if new, replace if it already exists. For the Edit Product feature this matters because the product was already cached when the seller first viewed it, so the update needs to overwrite that old row with the fresh data from the server, ensuring that offline browsing always shows the latest version the seller saved.


<img width="701" height="417" alt="image" src="https://github.com/user-attachments/assets/b96c8e69-a0cd-422b-bce8-3527e4eec8e3" />

- Evidence for chat

Trim to 100 messages when writing at Hive 

<img width="703" height="198" alt="image" src="https://github.com/user-attachments/assets/55cf98a6-062b-4de1-a11b-408eb927986c" />

Stale-while-revalidate at openRoom

<img width="635" height="504" alt="image" src="https://github.com/user-attachments/assets/656977f2-4d17-4a9b-b01a-3cca21047439" />


### 9.2 Kotlin Caching Strategy

| Feature | Cached data | Cache usage | Cache invalidation/update strategy | Evidence |
|---|---|---|---|---|
| Recently Viewed Products | List of up to 10 recently viewed products, stored as Product objects in memory. | Used in the Home screen when the user toggles to "Recently Viewed" mode. Products are first checked in the LRU cache for instant loading. If the cache is empty, products are loaded from Room (filtered by wasViewedByUser = true) and then stored in the cache for future access. | LRU (Least Recently Used) policy: the cache holds a maximum of 10 products. When the user views a new product and the cache is full, the least recently used product is evicted automatically. The cache is also updated every time the user opens a product detail. | RecentlyViewedLruCache.kt, HomeViewModel.kt (loadRecentlyViewed(), addToRecentlyViewed()), LandingPageScreen.kt (toggle between Recently Added and Recently Viewed). |
| Intelligent Draft & Media Manager | Bitmap thumbnails of product draft images. | Used in the "My Drafts" screen to display product previews instantly during list scrolling. | LRU (Least Recently Used) policy: The system automatically evicts the oldest thumbnails when the memory limit (1/8 of available RAM) is reached. | DraftImageCache.kt and MyDraftsScreen.kt. |

---

## 10. Micro-optimization Strategies

> The sprint requires profiling before the micro-optimization, implementation of the optimization, and profiling after the optimization. The Wiki must show code and profiling results before and after.



### Flutter
### 10.1 Selected Feature or Component for Micro-optimization

| Platform | Feature / Component | Reason for optimization |
|---|---|---|
| Flutter | `Home View`, `Catalog View`, `Product Detail View` | `There are four potential problems that can be solved with render micro-optimizations: the Home hero and search bar can be extracted as top-level widgets passed through the Consumer's child widget, preventing them from being rebuilt in each notifyListener. In the Catalog, the per-key setState can be replaced with a ValueNotifier limited to the × icon. In the product details, the global context.watch can be reduced to a Selector that only repaints the core of the AppBar. Finally, a RepaintBoundary in the IndexedStack isolates the tabs from the navbar repaints.` |


#### 10.2 Profiling Before Optimization
- **Profiling tool used:** `Dart Dev Tools`
- **Initial results:** 
Memory used: 163 MB
<img width="527" height="388" alt="image" src="https://github.com/user-attachments/assets/61f58653-8f0c-4adf-bf71-595a5342e459" />

Performance: 50 fps (Average)

<img width="569" height="138" alt="image" src="https://github.com/user-attachments/assets/1f700ad5-97c9-4e56-974c-cf678dbfc919" />

#### 10.3 Optimization Implementation

Four micro-optimizations were applied: 

1. The Home hero and search bar were extracted as top-level widgets passed through the Consumer's child widget, preventing them from being rebuilt in each notifyListener.

home_view.dart

<img alt="WhatsApp Image 2026-05-22 at 11 58 16 PM" src="https://github.com/user-attachments/assets/145cc73e-29e4-4455-a684-5425ee0511c4" />

<img  alt="WhatsApp Image 2026-05-22 at 11 56 14 PM" src="https://github.com/user-attachments/assets/a30ce994-8fed-4fd7-b89e-ac1429f73a67" />

<img  alt="WhatsApp Image 2026-05-22 at 11 57 03 PM" src="https://github.com/user-attachments/assets/d7da4dab-7fc0-4ee3-b5d9-c394d188853d" />

<img  alt="WhatsApp Image 2026-05-22 at 11 57 31 PM" src="https://github.com/user-attachments/assets/5b06c869-48df-461c-b638-50083b70fe82" />

2. In the Catalog, the per-key setState was replaced with a ValueNotifier limited to the × icon. 

catalog_view.dart

<img  alt="WhatsApp Image 2026-05-22 at 11 58 47 PM" src="https://github.com/user-attachments/assets/c877ba21-044f-41d9-93d6-852a860d878d" />

<img  alt="WhatsApp Image 2026-05-22 at 11 59 29 PM" src="https://github.com/user-attachments/assets/0deef963-6d7b-46ab-89dc-8f35c8104d72" />

3. In the product details, the global context.watch was reduced to a Selector that only repaints the core of the AppBar. 

product_detail.dart

<img alt="image" src="https://github.com/user-attachments/assets/c8cd143a-fb7c-4c22-9baf-02eef95564e6" />


4. A RepaintBoundary in the IndexedStack isolates the tabs from the navbar repaints.

main_screen.dart

<img  alt="image" src="https://github.com/user-attachments/assets/a5a0a385-f319-4624-bcdf-9dbb2165a5da" />


#### 10.4 Profiling After Optimization

Memory used: 126 MB

<img width="525" height="452" alt="image" src="https://github.com/user-attachments/assets/28486cda-d640-4c86-9b3f-9f3a2f91a896" />

Performance: 58 fps (Average)

<img width="827" height="195" alt="image" src="https://github.com/user-attachments/assets/bcb5b311-9e5a-441d-894a-26836eaf8f16" />

#### 10.5 Results Comparison


| Platform | Before optimization | After optimization | Improvement |
|---|---|---|---|
| Flutter | `163 MB used` | `126 MB Used` | `Since we re-organized the items in order to show the same UI while having to render less separated items, now the memory recognizes less elements at the same time, this change represents a 22% of reduction in the memory needed` |
| Flutter| `50 FPS Average)` | `58 FPS Average` | `Due to the decrease in the number of repaints done in the UI, now the system can have a smoother behaviour, specially in actions like scrolling or moments when the system shows animations, the change represents a 16% of increase in the average FPS` |

### Kotlin

### 10.1 Selected Feature or Component for Micro-optimization

| Platform | Feature / Component | Reason for optimization |
|---|---|---|
| Kotlin | Product creation image upload (`ProductRepository.kt - createProduct`) | The product creation flow was sending the original selected image during upload. When testing with an 8.5 MB image, the backend rejected the request with `HTTP 413 Payload Too Large`. Also, processing the original image caused high memory pressure during publication. Therefore, the upload process needed to be optimized by reducing the image size before creating the multipart request. |
| Kotlin | Home screen data loading (HomeViewModel.kt - loadData()) | The Home screen was loading products and trending categories using viewModelScope.launch(Dispatchers.Main) as the parent coroutine dispatcher. This caused all coroutine setup code to run on the Main thread, which is responsible for rendering the UI at 60fps. Any extra work on this thread can cause frame drops and janks. The optimization moved the parent coroutine to run without an explicit dispatcher and restricted Dispatchers.Main usage only to UI state updates using withContext(Dispatchers.Main). |


### 10.2 Micro-optimization 1 - Product Creation Image Upload Optimization

### Overview

This micro-optimization focused on the product creation flow inside AndesHub.

When sellers publish products, they can select images directly from their device gallery. Modern smartphones usually generate high-resolution images with large file sizes, which means the application needs to process large amounts of image data before sending the multipart request to the backend.

Because of this, the image upload process became a good candidate for optimization.

---

### Profiling Tool Used

The optimization process was analyzed using:

- Android Studio Profiler
- Memory Profiler

The profiling session focused on the product publication flow while uploading the same image during all tests.

---

### Profiling Before Optimization

#### Scenario Tested

The same product image with a size of **8.5 MB** was used during all profiling tests.

The test scenario consisted of:
1. Opening the `Post an Item` screen.
2. Selecting a product image from the device gallery.
3. Publishing the product.

---

### Initial Implementation

Before the optimization, the selected image was converted directly into a `ByteArray` using `readBytes()` before creating the multipart request.

This meant that:
- the application loaded the complete image into memory,
- the multipart payload used the original image size,
- large images generated higher memory usage during publication.

#### Code Before Optimization

<img width="921" height="460" alt="image" src="https://github.com/user-attachments/assets/09f9da60-4cd0-4d4b-b8ff-16adbd4b85b1" />

---

### Initial Profiling Results

During the publication flow, the Memory Profiler showed a visible memory increase while the image was being processed.

This behavior occurred because the app worked with the original image size throughout the upload preparation stage.

Evidence:

<img width="921" height="396" alt="image" src="https://github.com/user-attachments/assets/f6aef39f-f1aa-4dba-b2b3-2ba16c3ccae0" />
Figure. Memory profiling before optimization.

---


### Optimization Description

The optimization was implemented in ProductRepository.kt, specifically inside the createProduct() method.

Instead of uploading the original image directly, the new implementation preprocesses the image before creating the multipart request.

The optimization performs the following steps:

1. Reads only the image dimensions initially using BitmapFactory.Options.
2. Calculates an appropriate inSampleSize.
3. Resizes the image to a maximum dimension of 1200 px.
4. Compresses the image using JPEG compression at 80% quality.
5. Creates the multipart request using the compressed image.

This approach significantly reduces the amount of image data processed during publication while maintaining acceptable image quality for marketplace products.


#### Code after Optimization

<img width="921" height="650" alt="image" src="https://github.com/user-attachments/assets/589effed-2ef6-4730-a249-d1022301286a" />

<img width="921" height="521" alt="image" src="https://github.com/user-attachments/assets/fb031aa6-e87f-44b2-a622-a662da9c1406" />


---

### Why This Optimization Improves Performance

The optimized implementation improves the product publication flow because:

- the app no longer works with the original image dimensions,
- less image data is processed during upload preparation,
- compressed images generate smaller multipart payloads,
- memory behavior becomes more stable during publication,
- the application becomes more suitable for real mobile devices with limited memory resources.

---

### Profiling After Optimization
#### Final Profiling Scenario

After implementing the optimization, the same publication test was repeated using the exact same image of 8.5 MB.

The same user flow was executed:

1. Open product publication screen.
2. Select image from gallery.
3. Publish product.

#### Final Results

After the optimization:

- the image was resized before upload,
- the multipart payload became smaller,
- the publication flow behaved more smoothly,
- memory usage became more stable during image processing.

The Memory Profiler showed a more controlled memory behavior after the image compression stage because the app processed a reduced version of the image instead of the original full-resolution image.

Evidence: 

<img width="921" height="396" alt="image" src="https://github.com/user-attachments/assets/d398e459-0567-4493-8f89-8227a3ff8b32" />
Figure. Memory profiling after optimization.

#### Quantitative analysis

Using Android Studio Memory Profiler, the memory usage after the optimization stayed within a stable range during the product publication flow.

From the profiling graph:

| Metric | Observed value |
|---|---|
| Image tested | 8.5 MB |
| Memory before interaction | ~180 MB |
| Memory after image processing | ~210 MB |
| Approximate memory increase | ~30 MB |
| Memory behavior after processing | Stable, without continuous growth |
| Threads during test | 84 |
| RenderThread state | Sleeping most of the time |

The optimized implementation showed a controlled memory increase of approximately **30 MB** during image processing. After the image was compressed and prepared for upload, memory usage remained stable instead of continuously increasing.

This indicates that the optimization reduced the impact of large image processing during product publication and avoided unnecessary memory growth after the upload preparation stage.


## 10.3 Micro-optimization 2 - Home Screen Data Loading Dispatcher Optimization

### Overview

This micro-optimization focused on the Home screen data loading flow inside AndesHub.

When users open the Home screen, the app needs to fetch two data sources simultaneously: the product list and the trending categories. The original implementation launched the parent coroutine using `Dispatchers.Main`, which caused unnecessary work to run on the UI thread.

### Profiling Tool Used

The optimization process was analyzed using:
- Android Studio Profiler
- Live Telemetry (CPU and Memory)

---

### Profiling Before Optimization

#### Scenario Tested

The test scenario consisted of:
1. Opening the Home screen from a cold start
2. Waiting for products and trending categories to load
3. Navigating between screens

#### Initial Implementation

Before the optimization, `loadData()` used `viewModelScope.launch(Dispatchers.Main)` as the parent coroutine. This meant that:
- All coroutine setup code ran on the Main thread
- State updates like `_uiState.value = HomeUiState.Loading` blocked the UI thread
- The Main thread was occupied with non-UI work during data loading

#### Code Before Optimization

<img width="896" height="719" alt="Captura de pantalla 2026-05-23 013927" src="https://github.com/user-attachments/assets/2c34c623-be01-4d6e-9730-1b41ea090d62" />

<img width="692" height="280" alt="Captura de pantalla 2026-05-23 013935" src="https://github.com/user-attachments/assets/8a598498-ebfb-42bf-848b-617130a89763" />



#### Initial Profiling Results

<img width="921" height="400" alt="Captura de pantalla 2026-05-23 005921" src="https://github.com/user-attachments/assets/e4f2c11d-dcf1-43ab-8da9-16515466d177" />

Observed metrics before optimization:

| Metric | Observed value |
|---|---|
| Total memory | 154.5 MB |
| Java heap | 14.7 MB |
| Graphics memory | 60.2 MB |
| Threads | 75 |
| App CPU | 0% (Main thread blocked) |

The App CPU showing 0% indicates the Main thread was occupied with coroutine setup work instead of rendering the UI.

---

### Optimization Description

The optimization was implemented in `HomeViewModel.kt`, specifically inside the `loadData()` method.

Instead of launching the parent coroutine on `Dispatchers.Main`, the new implementation:
1. Launches the parent coroutine without an explicit dispatcher
2. Uses `withContext(Dispatchers.Main)` only when updating UI state
3. Keeps all data loading work on `Dispatchers.IO`

### Code After Optimization

<img width="876" height="739" alt="Captura de pantalla 2026-05-23 014045" src="https://github.com/user-attachments/assets/807f5a2b-4b6b-4624-9058-47d698cc821b" />

<img width="755" height="345" alt="Captura de pantalla 2026-05-23 014053" src="https://github.com/user-attachments/assets/809d1755-ddaf-4399-b9dd-f26b16117d1f" />


### Why This Optimization Improves Performance

The optimized implementation improves the Home screen loading flow because:
- The Main thread is no longer occupied with coroutine setup work
- UI state updates are explicitly switched to the Main thread only when needed
- The app follows Android best practices for coroutine dispatcher usage
- The rendering pipeline stays unblocked during data loading

---

### Profiling After Optimization

#### Final Profiling Scenario

The same test was repeated:
1. Opening the Home screen from a cold start
2. Waiting for products and trending categories to load
3. Navigating between screens

#### Final Results

<img width="900" height="400" alt="Captura de pantalla 2026-05-23 005309" src="https://github.com/user-attachments/assets/da286d2f-f9f2-4c9a-9682-c63a22bf3b8f" />

| Metric | Before | After |
|---|---|---|
| Total memory | 154.5 MB | ~128-140 MB |
| Threads | 75 | 79 |
| App CPU | 0% | 13% |
| CPU pattern | Irregular frequent spikes | Concentrated ordered spikes |

The App CPU increasing from 0% to 13% after the optimization is the key indicator - it shows the Main thread is now correctly used only for UI rendering instead of being blocked by coroutine setup work. The more ordered CPU spike pattern also indicates that the IO work is properly isolated from the Main thread.

### 10.4 Micro-optimization 3 - Home Screen Product Filter with derivedStateOf

#### Overview
This micro optimization focused on the product filtering logic in LandingPageScreen.kt. When users type in the search bar on the Home screen, the app filters the product list to match the search query and selected category. The original implementation recomputed this filter on every recomposition, even when the search query and category had not changed.

#### Profiling Tool Used
The optimization process was analyzed using:
- Android Studio Profiler
- Find CPU Hotspots (Java/Kotlin Method Recording)

The profiling session focused on the Home screen while typing in the search bar.

#### Profiling Before Optimization

**Scenario Tested**

The test scenario consisted of:
- Opening the Home screen
- Typing several characters in the search bar rapidly
- Observing CPU activity in the Flame Chart

**Initial Implementation**

Before the optimization, the product filter ran directly inside the composable with no caching:

<img width="640" height="164" alt="image" src="https://github.com/user-attachments/assets/26d05cf0-f99b-4847-a9ec-4ce259976a73" />

This meant that:
- The full filter iterated over every product on every recomposition
- Unrelated state changes (like showHistory) also triggered the filter
- The main thread performed unnecessary work on every keystroke

**Initial Profiling Results**

<img width="1277" height="556" alt="image" src="https://github.com/user-attachments/assets/1c7c41ae-4965-4efd-9e04-2de325ffa13f" />

#### Optimization Description

The optimization was implemented in LandingPageScreen.kt. Instead of running the filter on every recomposition, it is now wrapped in remember + derivedStateOf so it only recomputes when state.products, searchQuery, or selectedCategory actually change.

**Code After Optimization**

<img width="1185" height="409" alt="image" src="https://github.com/user-attachments/assets/e59f27f7-fd29-4d28-9e28-df3a86d1e5a8" />



#### Why This Optimization Improves Performance
- The filter no longer runs on every recomposition
- Only meaningful state changes trigger a recomputation
- The main thread is freed from redundant work during typing
- The user experience remains identical, the filter result is the same

#### Profiling After Optimization

<img width="909" height="371" alt="image" src="https://github.com/user-attachments/assets/070560f0-5777-4e88-943b-9997a26dcc91" />


# Results Comparison 

| Platform | Before optimization | After optimization | Improvement |
|---|---|---|---|
| Kotlin | The app processed the original 8.5 MB image directly, generating a visible memory peak during upload preparation. | The image was resized to a maximum dimension of 1200 px and compressed at 80% quality. Memory increased approximately from ~180 MB to ~210 MB and then remained stable. | The publication flow became more predictable, with a controlled memory increase of around ~30 MB and no continuous memory growth after processing. |
| Kotlin | The Home screen launched the parent coroutine using Dispatchers.Main, causing all coroutine setup code to run on the UI thread. The App CPU showed 0% during loading, indicating the Main thread was blocked by non-UI work. Total memory was 154.5 MB with 75 threads | The parent coroutine now launches without an explicit dispatcher. withContext(Dispatchers.Main) is used only for UI state updates. App CPU increased to 13%, threads increased to 79, and CPU spikes became more concentrated and ordered. | The Main thread is no longer blocked by coroutine setup work. The rendering pipeline stays unblocked during data loading, following Android best practices for coroutine dispatcher usage. | 
| Kotlin | The product filter ran on every recomposition in LandingPageScreen, including recompositions caused by unrelated state changes. The Flame Chart showed frequent filter invocations while typing in the search bar. | The filter is now wrapped in remember + derivedStateOf and only recomputes when searchQuery, selectedCategory, or state.products change. The Flame Chart shows significantly fewer filter invocations during the same interaction. | Reduced unnecessary recompositions during search, freeing the main thread from redundant computation and improving UI responsiveness during product filtering. |

