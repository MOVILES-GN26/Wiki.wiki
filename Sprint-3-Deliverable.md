# Content

1. [Business Questions](#1-business-questions)
   * [Flutter](#flutter)
   * [Kotlin](#kotlin)
2. [Eventual Connectivity Strategies](#eventual-connectivity-strategies)
   * [Flutter Scenarios](#flutter-1)
   * [Kotlin Scenarios](#kotlin-1)
3. [Local Storage](#local-storage)
   * [Flutter Scenarios](#flutter-2)
   * [Kotlin Scenarios](#kotlin-2)
4. [Multi-Threading Scenarios](#multi-threading-scenarios)
   * [Flutter Scenarios](#flutter-3)
   * [Kotlin Scenarios](#kotlin-3)
5. [Caching Strategies](#caching-strategies)
   * [Flutter Scenarios](#flutter-4)
   * [Kotlin Scenarios](#kotlin-4)
6. [List of Implemented Features](#caching-strategies)
   * [Flutter](#flutter-5)
   * [Kotlin](#kotlin-5)
7. [Team Contributions Index](#sprint-3--team-contributions-index)

# 1. Business Questions

## Flutter
| # | Type | Business question | Implemented by | Rationale |
| --- | --- | --- | --- | --- |
|  |  | |  |  |
| |  |  |  | 

## Kotlin
| # | Type | Business question | Implemented by | Rationale |
| --- | --- | --- | --- | --- |
| 1| 3 | What percentage of product visits come from Home vs Catalog vs Favorites? |  Ximena Lopez  |  |
| |  |  |  | 


# Eventual Connectivity Strategies


For Sprint 3, AndesHub manages eventual connectivity scenarios in the main flows where the user depends on backend data or network availability. The goal is to avoid crashes, preserve a useful experience when the device is offline, and prevent actions that could leave the system in an inconsistent state.

## Flutter 
### Managed Scenarios

#### **1. Offline access to recently viewed products in Home and Catalog**

When the user opens products in detail, the app stores those products locally using Hive. If the user later loses internet connection, the app can still show recently viewed products in the Home and Catalog screens.

**Behavior without connection:**
- The user can still see products that were previously opened
- The app shows locally stored data (from `_productStatsBox`) instead of depending only on the backend
- Cached product images display from phone storage (via CachedNetworkImage)
- Home shows trending categories from `_homeBox` snapshot
- Catalog filters work on locally cached products

**How it works under the hood:**
A small piece of code called `ConnectivityViewModel` is always listening for changes in the phone's WiFi/data signal (using the `connectivity_plus` plugin). When the user is offline, the Home and Catalog screens stop asking the backend and instead read from the on-device storage:
- A snapshot of trending categories (saved in Hive when last online)
- A list of products the user already viewed (saved in Hive each time they opened a product detail)
- The product images themselves (saved on disk by the image cache, see Caching Strategies)

While offline, a small banner shows at the top of the screen: *"Offline · browsing local products"*.

**Behavior when WiFi returns:**
- The connectivity listener detects we're back online and the banner disappears.
- Home and Catalog re-fetch fresh data from the backend in the background and update the local snapshots.
- The user keeps browsing without interruption — old data is silently replaced as fresh data arrives.
- A background prefetch (`PrefetchService`) also tops up the cache so the next offline session has the latest data.

**Reasoning:** This strategy improves availability because users can continue browsing products they recently interacted with, even if the backend or internet connection is unavailable. Students between buildings with WiFi drops can still see what they were searching for. When connection returns, fresh data updates transparently.

---

#### **2. Local filtering in Catalog when offline**

In the Catalog screen, when there is no internet connection, filters are applied over the products stored locally in Hive.

**Behavior without connection:**
- The user can still filter products locally
- The filter does not call the backend
- Results are limited to cached/recently viewed products stored in `_productStatsBox`
- Filter operations happen in-memory using Dart's Iterable methods
- Filter UI shows disclaimer: "Results from your browsing history"
- Empty results show: "No products match in your offline cache"

**How it works under the hood:**
When the connectivity listener says we're offline, the Catalog screen stops making API calls and runs the filters directly over the products we already had cached. The filter logic (category, condition, price sort) is a simple client-side `.where(...)` on the in-memory list, so it feels instant — no network latency. The only difference the user sees is the disclaimer that explains they're searching their own browsing history.

**Behavior when WiFi returns:**
- The filter the user already applied stays selected — they don't have to reapply anything.
- The next filter change calls the backend instead of the local cache, so results become complete again.
- New backend results are saved to the cache so the next offline session has more to work with.
- The "Results from your browsing history" disclaimer disappears.

**Reasoning:** This keeps the Catalog screen functional offline while making clear that the app is working with locally available data. Students can refine browsing without WiFi. When connection returns, backend filtering provides complete results instead of just historical cache.

---

#### **3. Payment receipt upload blocked without connection**

In the Product Detail screen, when the user presses Buy Now, the app displays the payment receipt upload flow. However, if there is no internet connection, the app does not allow the user to upload or submit the payment receipt.

**Behavior without connection:**
- The upload action is blocked
- The submit/payment confirmation action is blocked
- The app shows a message: **"This action requires internet connection"**
- Button is disabled and grayed out
- OfflineBanner displays: "Offline · payment actions unavailable"

**How it works under the hood:**
When the connectivity listener reports the phone is offline, the "Buy Now" button on the Product Detail screen is shown grayed out (opacity 0.5) and tapping it does nothing. Unlike product drafts, payments are NEVER saved to a local queue for later — money and inventory have to be verified by the backend in real time.

**Behavior when WiFi returns:**
- The "Buy Now" button lights back up automatically.
- The offline banner disappears.
- The user can now tap Buy Now and the payment flow opens normally.
- The receipt is uploaded to the backend, which validates it and confirms the purchase before updating inventory.
- If the upload fails after reconnect (e.g. flaky signal), the user can retry from the same screen.

**Reasoning:** Uploading a payment receipt is a critical transactional action. Allowing it without connection could create inconsistencies, lost payment records, or incomplete purchase transactions. Critical transactions CANNOT be queued locally (unlike draft products) because they involve real money and inventory changes. When connection returns, the payment system is immediately available for use. This protects students' money and maintains transaction integrity.

---

#### **4. Product creation blocked without connection**

In the Create Product flow, when there is no internet connection, the user can write a draft product offline and save it for later publishing. When WiFi returns, the app automatically publishes queued drafts without user intervention.

**Behavior without connection:**
- User CAN open Create Product form
- User CAN fill in product details (title, description, price, images)
- User CAN save draft locally
- Draft is queued in `_pendingPostsBox` (waiting to be posted)
- User CANNOT click "POST" button - it's disabled with message: **"Connect to internet to post"**
- Product is stored as a pending/queued item with images saved locally in `/pending_queue/` subfolder
- SnackBar shows: **"No connection. Your item was saved and will be posted automatically when you're back online."**

**How it works under the hood:**
The Create Product form is fully usable offline — the user can pick photos, fill in everything, and tap POST. When the upload fails because there's no internet, the app catches the error and instead saves the product as a draft:
- The product info goes into a Hive queue (`_pendingPostsBox`).
- The selected images are moved into a private folder (`pending_posts_images/{postId}/`) so they can't accidentally be deleted while waiting.
- An event is broadcast through the queue event bus, which triggers the SnackBar that tells the user the item was saved for later.

**Behavior when WiFi returns:**
- The connectivity listener notices we're back online and tells the network sync listener to drain every queue.
- The app loops through the saved drafts and uploads them one by one.
- Each successful upload is removed from the queue and its images are deleted from disk.
- If the upload fails again, the draft stays queued for the next reconnect.
- A SnackBar confirms how many items were published: *"1 pending item was published"* or *"3 pending items were published"*.


**Reasoning:** Allowing users to create and queue drafts offline improves UX, they can work anytime and the app remembers their work. Drafts with images are persisted separately so reconnection doesn't lose them. When WiFi returns, automatic sync publishes everything without user action. Blocking the POST action prevents incomplete or duplicated product publications. This respects both the user's time and the system's data integrity.


## Kotlin

### Managed scenarios

#### 1. Offline access to recently viewed products in Home and Catalog

When the user opens products in detail, the app stores those products locally using Room. If the user later loses internet connection, the app can still show recently viewed products in the Home and Catalog screens.

**Behavior without connection:**
- The app does not crash.
- The user can still see products that were previously opened.
- The app shows locally stored data instead of depending only on the backend.

**Reasoning:**
This strategy improves availability because users can continue browsing products they recently interacted with, even if the backend or internet connection is unavailable.

**Implemented by**
Ximena Lopez 

---

#### 2. Local filtering in Catalog when offline

In the Catalog screen, when there is no internet connection, filters are applied over the products stored locally.

**Behavior without connection:**
- The user can still filter products locally.
- The filter does not call the backend.
- Results are limited to cached/recently viewed products.

**Reasoning:**
This keeps the Catalog screen functional offline while making clear that the app is working with locally available data.

**Implemented by**
Ximena Lopez 

---

#### 3. Payment receipt upload blocked without connection

In the Product Detail screen, when the user presses **Buy Now**, the app displays the payment receipt upload flow. However, if there is no internet connection, the app does not allow the user to upload or submit the payment receipt.

**Behavior without connection:**
- The upload action is blocked.
- The submit/payment confirmation action is blocked.
- The app shows a message explaining that this action requires internet connection.

**Reasoning:**
Uploading a payment receipt is a critical transactional action. Allowing it without connection could create inconsistencies, lost files, or incomplete purchase records. Therefore, the app prevents this action until a stable connection is available.

**Implemented by**
Ximena Lopez 

---

#### 4. Product creation blocked without connection

In the Create Product flow, if the user is not connected to the internet, the app does not allow the product to be posted.

**Behavior without connection:**
- The user can be informed that posting is unavailable offline.
- The app prevents the final post action.
- The product is not sent partially or incorrectly to the backend.

**Reasoning:**
Creating a product requires synchronizing data with the backend, including product information and possibly images. Blocking the action offline avoids duplicated, incomplete, or inconsistent product publications.

**Implemented by**
Ximena Lopez 

---

#### 5. Login blocked without connection

In the Login screen, if the user tries to sign in without an internet connection, the app prevents the action and shows a clear error message.

**Behavior without connection:**
- The login attempt fails gracefully
- The user sees a message indicating there is no connection
- No partial or inconsistent data is sent to the backend

**Reasoning:**
Login requires backend validation of credentials. Allowing the action offline would leave the user in an uncertain state or waiting for the login to be completed, they wouldn't know if they actually signed in or not. Blocking it and communicating clearly is more honest and less confusing.

**Implemented by**
Santiago Pineda

---

#### 6. Login session preservation

If the user is already signed in and loses internet connection, the app uses locally cached credentials and user data to keep the session active.

**Behavior without connection:**
- The session remains active
- The app loads user data from local cache
- The user is not forced to sign in again

**Reasoning:**
Losing connection shouldn't mean losing access to the app. Since the user already authenticated, their data is stored securely in EncryptedSharedPreferences and an in-memory LRU cache. This lets them continue using the app without interruption.

**Implemented by**
Santiago Pineda

---

#### 7. Edit profile offline

If the user edits their profile without internet connection, the changes are saved locally and automatically synced with the backend when the connection is restored.

**Behavior without connection:**
- The user can still edit and save profile changes
- Changes are stored locally in EncryptedSharedPreferences
- The app navigates back normally, without showing an error
- When connection returns, changes sync automatically in the background

**Reasoning:**
Blocking profile edits offline felt unnecessarily restrictive. Since profile data is lightweight, saving it locally and syncing later is a better experience, the user gets their work done, and the backend catches up when it can.

**Implemented by**
Santiago Pineda

---

#### 8. My Listings offline

In the Profile screen, if the user has no internet connection, the app displays their previously loaded listings from the local Room database instead of failing.

**Behavior without connection:**
- The listings section loads from the local Room cache
- The user can still see their published products
- No error is shown if cached data is available

**Reasoning:**
A seller checking their own listings is a common action. Showing cached data in this case is more useful than showing an empty screen or an error, the data is recent enough to be helpful, and it keeps the profile screen functional even offline.

**Implemented by**
Santiago Pineda

### General connectivity behavior

Across these scenarios, AndesHub follows these principles:

- Read-only features can use local data when possible.
- Critical write actions are blocked when there is no connection.
- The app shows clear feedback instead of failing silently.
- Local storage is used to preserve recently viewed product information.
- The user experience remains stable even when the backend is unavailable.

### Summary

The eventual connectivity strategy separates features into two groups:

| Feature | Offline behavior |
|---|---|
| Home product browsing | Shows recently viewed local products |
| Catalog product browsing | Shows recently viewed local products |
| Catalog filters | Filters local products |
| Product detail | Can show stored product information when available |
| Buy Now receipt upload | Blocked without connection |
| Receipt submission | Blocked without connection |
| Create product | Blocked without connection |

This design balances usability and data consistency. The app remains useful for browsing previously accessed products, while preventing sensitive actions such as payments or product creation from being executed without internet connection.

# Local Storage
AndesHub uses complementary storage mechanisms to persist data, enable offline functionality, and protect sensitive information.


## Flutter

### Managed Storage Scenarios

#### **1. Home and Catalog Browsing** (uses SQLite + Hive)

When the user browses products in Home and Catalog screens, the app stores product information locally so it can be displayed offline or used for fast local filtering.

**What it stores:**
- **SQLite (listings table):** Write-through cache of catalog products (title, description, category, price, images, seller info)
- **SQLite (recent_views table):** Timestamps of when user opened each product
- **Hive (_productStatsBox):** Recently viewed products with metadata (timestamp, view count)
- **Hive (_homeBox):** Trending categories snapshot
- **SQLite (search_history table):** User's search queries for autocomplete

**How it works under the hood:**
We split the storage between two tools because they're good at different things. **SQLite** (the same kind of database used inside almost every mobile app) handles the catalog because we need to filter and search by multiple columns at once — *"products in this category, sorted by price, in this building"*. **Hive** (a fast key-value store, similar to a tiny dictionary on disk) handles the snapshots we want to read instantly when the screen first opens.

The catalog database lives at `andeshub.db` and has indexes on category, building, and price, so even with 1000+ products searches stay fast. Listings older than 30 days are auto-deleted in the background by `purgeStaleListings()` so the database doesn't grow forever.

**When data flows in and out:**
- App starts (online) → the prefetch service downloads fresh products and writes them into SQLite.
- User filters the catalog (online) → backend results are saved into SQLite for next time.
- User opens a product → that product is also saved to a Hive box so Home can mark it as "recently viewed".
- After 30 days untouched → product is deleted from SQLite automatically.
- On logout → these tables stay (they're tied to the phone, not the user).

**Why two tools instead of one:**
- SQLite is great when we need *complex queries* (multiple filters, sorting, joins).
- Hive is great when we just need to *grab a value by its key really fast* (no querying needed).
- Using each for what it's best at keeps both Home and Catalog snappy.

---

#### **Favorites Management** (uses Hive)

When the user marks products as favorites or browses the Favorites screen, the app stores and retrieves this information from a local Hive box.

**What it stores:**
- **Hive (_favoritesBox):** Products user marked as favorites (full product objects with metadata)

**How it works under the hood:**
We use Hive (a tiny key-value database on the phone) because favorites is mostly *"is this product favorited or not?"* — a simple yes/no lookup, repeated many times across screens. Hive answers that instantly without any querying, which is exactly what we need. Each entry stores a full product object so the Favorites screen can render even without internet.

**When data flows in and out:**
- User taps the heart → product is saved to Hive immediately (the UI feels instant).
- Favorites screen opens → it loads from Hive first (no waiting for the network) and then refreshes from the backend in the background.
- App is offline → favorites still show from Hive, no network call needed.
- User logs out → favorites are wiped from Hive (this data belongs to the user, not the phone).

**Why Hive (and not SQLite):**
- We never need to filter or sort favorites by complex criteria, so SQLite's query power would be overkill.
- Reads and writes feel instant, which matters for an action the user does dozens of times.

---

#### **Product Creation Drafts** (uses Hive + FileSystem)

When the user creates a product offline or their POST request fails, the app saves the draft locally so it can be published automatically when WiFi returns.

**What it stores:**
- **Hive (_pendingPostsBox):** Product metadata for drafts queued to be published (title, description, price, category, images list)
- **FileSystem (pending_posts_images/{postId}/):** Actual product images in local storage
- **Hive (_pendingViewsBox):** View events queued for analytics sync

**How it works under the hood:**
A draft is two pieces of data — text fields (title, price, etc.) and image files. Each piece is saved differently:
- **Text fields** go into a Hive queue, where each draft has its own ID and timestamp.
- **Image files** are physically moved into a private folder (`pending_posts_images/{postId}/`) inside the app's storage. Why move and not copy? Because the original images live in the "drafts" folder, which gets cleaned up when the user starts a new post. Moving them into a per-draft subfolder protects them from being deleted by accident.

When WiFi returns, the network sync listener loops through the queue and uploads each draft. Successful uploads are removed and their image folders are wiped; failed ones stay in the queue for the next reconnect.

**When data flows in and out:**
- User hits POST while offline → text fields saved to Hive, images moved into the per-draft folder.
- Reconnect → drafts are uploaded one by one.
- On success → draft removed from Hive, images deleted from the phone.
- On failure → draft stays for the next try.
- User sees a SnackBar: *"X pending items were published"* once the sync finishes.

**Why Hive + FileSystem (and not just one):**
- Hive is great for structured data (titles, prices, IDs) but stuffing binary image data into a database makes it bloated and slow.
- The phone's filesystem is built for files. Storing images on disk and only keeping the *path* in the queue keeps both fast and small.

---

#### **User Authentication & Credentials** (uses Secure Storage)

When the user logs in, tokens are stored securely so the app can authenticate future requests without asking for credentials again.

**What it stores:**
- **Secure Storage (access_token):** JWT for API authentication (expires in 1 hour)
- **Secure Storage (refresh_token):** Token for refreshing expired access token (expires in 7 days)
- **Secure Storage (lastLoginEmail):** Previously used email for login form convenience (no sensitive data)

**How it works under the hood:**
Tokens are sensitive — anyone with them can act as the user. So we don't write them to a normal file, we use the platform's encrypted keychain. On iPhone that means the **iOS Keychain** (encrypted by the OS itself), and on Android it means **EncryptedSharedPreferences** (hardware-backed encryption when the phone supports it). Our `StorageService` is a small wrapper that reads/writes through these APIs so the rest of the app doesn't have to know which platform it's on.

**When data flows in and out:**
- We **never** store passwords — only the short-lived tokens the backend gives us after a successful login.
- When the access token expires (1 hour), the backend replies with a "401 Unauthorized". The app catches this, uses the refresh token to silently get a new access token, and retries the request — the user never notices.
- When the user logs out, all tokens are wiped.

**Why this kind of storage instead of a regular file:**
- Encrypted by the operating system, often using a dedicated security chip on the phone.
- Survives app reinstalls (the keychain isn't part of the app's sandbox).
- Standard practice for any app that handles login.

---

#### **App Settings and Preferences** (uses SharedPreferences)

When the user changes app settings or the app remembers their last filter, this information is stored persistently and device-wide.

**What it stores:**
- **SharedPreferences (themePreference):** auto/light/dark theme setting
- **SharedPreferences (onboardingCompleted):** Whether user saw tutorial
- **SharedPreferences (lastCatalogFilters):** Category, condition, price sort from last search
- **SharedPreferences (defaultStoreId):** Store user selected for "Post as"
- **SharedPreferences (lastKnownLocation):** GPS coordinates (device-scoped fallback)

**How it works under the hood:**
Behind the scenes Flutter uses the platform's built-in lightweight settings store — `SharedPreferences` on Android and `NSUserDefaults` on iOS. We wrap both behind a single `PreferencesService` so the rest of the app just calls things like `prefs.themePreference` without caring about the platform. The only data types we save here are strings, booleans, and small numbers — anything more complex belongs in Hive or SQLite.

**When data flows in and out:**
- These settings **survive logout** because they belong to the phone, not the user (e.g. dark mode shouldn't reset every time you log out).
- They **stay until cleared** — there's no automatic expiry.
- If two people share the same phone, they share these settings (by design).

**Why this and not Hive or SQLite:**
- These settings are a handful of values, not a dataset. Using a full database would be overkill.
- It's the standard tool for "remember small choices" in mobile apps.

---

#### **Payment Receipt Storage** (uses FileSystem)

When the user uploads a payment receipt for product purchases, the app stores a local copy for records and dispute resolution.

**What it stores:**
- **FileSystem (payment_proofs/):** Screenshots/receipts uploaded for payment verification
- **FileSystem (post_drafts/):** Images user picked for new listing but hasn't uploaded yet

**How it works under the hood:**
Images live in the app's private folder on the phone (`getApplicationDocumentsDirectory()`), so they're invisible to other apps and to the user's photo gallery. Filenames are timestamped (e.g. `1640995200000000.jpg`) so two images picked at the same moment can't accidentally overwrite each other. A small `FileStorageService` is the only thing that talks to the disk — the rest of the app just asks for paths.

**When data flows in and out:**
- User picks an image for a new product → it's copied into `post_drafts/`.
- User hits POST offline → those images are moved into `pending_posts_images/{postId}/` so they can wait safely.
- Upload succeeds → images deleted from the phone (the backend now has them).
- Upload fails → images stay in the pending folder for the next retry.
- User uploads a payment receipt → a copy is also kept in `payment_proofs/` as a personal backup.

**Why disk and not a database:**
- Images are big and binary — databases get slow and bloated when used as image storage.
- Mobile platforms expect media files to have actual file paths (for sharing, attaching to emails, etc.).
- Storing them on disk and only keeping the *path* in the database is the standard pattern.




## Kotlin



# Multi-Threading Scenarios



## Flutter

## Kotlin


# Caching Strategies


## Flutter

## Kotlin


# List of Implemented Features



## Flutter

## Kotlin

