# Content

[Ethics Video](https://youtu.be/L8WqRAT1awM)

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
6. [List of Implemented Features](#list-of-implemented-features)

# 1. Business Questions

## Flutter
| # | Type | Business question | Implemented by | Rationale |
| --- | --- | --- | --- | --- |
| 1 | 3  | What percentage of completed transactions select on-campus pickup versus home delivery?| Sofia Rozo  |To analyze the preferred delivery methods of the university community, allowing the app to optimize 'on-campus' meeting point suggestions and determine if the platform is primarily serving local campus needs or broader commercial transactions.  |
| 2 | * (1&4) | How do the amounts of each purchase behave according to the categories? | Nicolás Murillo | Combine Type 1 to track telemetry data on money spent in the app and Type 4 to benefit from data that discriminates and compares earnings in different categories to properly focus future efforts | 

## Kotlin
| # | Type | Business question | Implemented by | Rationale |
| --- | --- | --- | --- | --- |
| 1| 3 | What percentage of product visits come from Home vs Catalog vs Favorites? |  Ximena Lopez  | To understand which section of the app most effectively drives product discovery and user engagement. By comparing visits coming from Home, Catalog, and Favorites, the team can optimize navigation design, prioritize high-performing entry points, and improve the overall marketplace experience for university students. |
| 2 | 3 | What percentage of purchases come from products that were previously saved as favorites? | María Juliana Ballesteros | To analyze whether the favorites feature effectively drives purchasing decisions among university students, allowing the app to optimize the discovery experience and determine if saving a product to favorites is a meaningful step in the buying journey or simply a passive browsing behavior. |
| 3 | 3 | What is the ratio of NFC logins versus standard email/password logins? | Santiago Pineda | To understand how students prefer to authenticate in the app, allowing the team to evaluate the adoption of the NFC feature and determine whether investing further in hardware based authentication is worthwhile. |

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
- The user keeps browsing without interruption. Old data is silently replaced as fresh data arrives.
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
When the connectivity listener says we're offline, the Catalog screen stops making API calls and runs the filters directly over the products we already had cached. The filter logic (category, condition, price sort) is a simple client-side `.where(...)` on the in-memory list, so it feels instant, no network latency. The only difference the user sees is the disclaimer that explains they're searching their own browsing history.

**Behavior when WiFi returns:**
- The filter the user already applied stays selected. They don't have to reapply anything.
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
When the connectivity listener reports the phone is offline, the "Buy Now" button on the Product Detail screen is shown grayed out (opacity 0.5) and tapping it does nothing. Unlike product drafts, payments are NEVER saved to a local queue for later, money and inventory have to be verified by the backend in real time.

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
The Create Product form is fully usable offline, the user can pick photos, fill in everything, and tap POST. When the upload fails because there's no internet, the app catches the error and instead saves the product as a draft:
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


---

#### **5. Seller order details available offline**

When a seller opens their own product detail, the app fetches the associated orders from the backend and stores them in Hive `_productOrdersBox`). If the seller later loses connection and reopens that product, the order data (delivery option, total, and payment proof URL) still shows up from the local cache.

How it works: `getOrdersByProduct` hits `GET /orders?product_id=…` first. If the request succeeds, the response is written to Hive before rendering. If it fails (no connection), it falls back to whatever was saved in `_productOrdersBox` last time. The payment proof image itself is cached on disk by `AndesHubImageCacheManager`, so it also renders offline after the first load.

When connection returns, the next time the seller opens the product the fresh order list is fetched and the Hive entry is overwritten silently.

**Reasoning:** It would be a scam posibility if a seller cann't see the payment proof if he/she doesn't have internet just before deliver the product, having the ability to see it contribute our seller to be more protected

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

---
#### 9. Offline access to favorites
**Behavior without connection:**

- The app does not crash.
- The user can still see all their previously saved favorite products.
- The app shows locally stored data from Room instead of depending only on the backend.
- The favorite state (filled heart) is preserved on the Product Detail screen, loaded from the local Room database.

**Behavior when WiFi returns:**

- The Favorites screen automatically re-fetches fresh data from the backend.
- The local Room database is updated with the latest favorites.
- The user keeps browsing without interruption.

**Reasoning:** A student checking their saved products is a common action. Showing cached favorites is more useful than showing an empty screen or an error. The data is recent enough to be helpful, and it keeps the Favorites screen functional even offline.

**Implemented by**
María Juliana Ballesteros

---

#### 10. Offline access to products and trending categories in Home
**Behavior without connection:**

- The user can still see products from their last online session, loaded from Room.
- Trending categories are still displayed, loaded from DataStore.
- The app does not show a blank screen or a generic error message.

**Behavior when WiFi returns:**

- The Home screen automatically re-fetches fresh products from the backend and updates Room.
- Trending categories are refreshed and saved to DataStore for the next offline session.
- The user sees updated content without having to manually refresh.

**Reasoning:** Students at Uniandes move between buildings constantly and WiFi drops frequently. Ensuring the Home screen always shows content (even offline) means the app remains useful regardless of connectivity conditions.

**Implemented by**
María Juliana Ballesteros

---

#### 11. Favorite action blocked without connection
**Behavior without connection:**

- The favorite action is blocked.
- The app shows a message: "No internet connection. Try again later."
- The current favorite state is preserved and not modified.

**Behavior when WiFi returns:**

- The favorite button becomes active again automatically.
- The user can add or remove favorites normally.
- The action is synced with the backend in real time.

Reasoning: Adding or removing a favorite requires backend synchronization. Allowing the action offline could leave the local and remote states inconsistent. Blocking it and communicating clearly is more honest and less confusing for the user.

**Implemented by**
María Juliana Ballesteros

---

#### 12. Store creation blocked without connection
**Behavior without connection:**

- The user can still open the Create Store form and fill in details.
- The Create button is disabled when there is no internet connection.
- The app shows a message explaining that an internet connection is required.
- No partial or inconsistent data is sent to the backend.

**Behavior when WiFi returns:**

- The Create button becomes active again automatically.
- The user can submit the form normally.
- The store is created and synced with the backend in real time.

**Reasoning:** Creating a store requires backend validation and synchronization, including store information and the logo image. Blocking the action offline avoids incomplete or inconsistent store publications and protects the integrity of the data.

**Implemented by**
María Juliana Ballesteros

#### 13. Register blocked without connection

In the register screen, if the user tries to register without an internet connection, the app prevents the action and shows a clear error message.

**Behavior without connection:**
- The register attempt fails gracefully
- The user sees a message indicating there is no connection
- No partial or inconsistent data is sent to the backend

**Reasoning:**
Register requires backend creation of credentials. Allowing the action offline would leave the user in an uncertain state or waiting for the login to be completed, they wouldn't know if they actually signed in or not. Blocking it and communicating clearly is more honest and less confusing.

**Implemented by**
Santiago Pineda

#### 14. Delete a product blocked without connection

In the `SettingsScreen`, users can manage their published listings and delete products directly from the listings section. If the user attempts to delete a product while there is no internet connection, the app blocks the action before opening the confirmation dialog and displays a clear error message through a snackbar.

**Behavior without connection:**
- The app checks network availability before allowing the delete flow  
- If there is no connection, the delete confirmation dialog is not shown  
- The user sees the message: *"No internet connection. Please try again later."*  
- No delete request is sent to the backend  
- The product remains visible in the listings grid with no local changes  

**Behavior with connection:**
- The user can tap the delete icon on a product  
- A confirmation dialog appears before deletion  
- If confirmed, the product is removed through the `ViewModel` backend request  

**Reasoning:**
Deleting a product requires successful communication with the backend to permanently remove the listing and keep data synchronized across sessions and devices. Allowing deletion while offline could create uncertainty about whether the product was actually removed. Blocking the action early and informing the user clearly provides a safer and more consistent experience.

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
| Catalog filters | Filters local cached products |
| Product detail | Can show stored product information when available |
| Buy Now receipt upload | Blocked without connection |
| Receipt submission | Blocked without connection |
| Create product | Blocked without connection |
| Login | Blocked without connection |
| Active session | Preserves signed-in session using local secure cache |
| Register | Blocked without connection |
| Edit profile | Saves changes locally and syncs when connection returns |
| My Listings | Shows cached listings from Room |
| Favorites screen | Shows cached favorite products |
| Favorite action | Blocked without connection |
| Home trending categories | Shows locally stored categories |
| Create store | Blocked without connection |
| Delete product from Settings | Blocked without connection |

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
We split the storage between two tools because they're good at different things. **SQLite** (the same kind of database used inside almost every mobile app) handles the catalog because we need to filter and search by multiple columns at once, *"products in this category, sorted by price, in this building"*. **Hive** (a fast key-value store, similar to a tiny dictionary on disk) handles the snapshots we want to read instantly when the screen first opens.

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
We use Hive (a tiny key-value database on the phone) because favorites is mostly *"is this product favorited or not?"*, a simple yes/no lookup, repeated many times across screens. Hive answers that instantly without any querying, which is exactly what we need. Each entry stores a full product object so the Favorites screen can render even without internet.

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
A draft is two pieces of data: text fields (title, price, etc.) and image files. Each piece is saved differently:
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
Tokens are sensitiv, anyone with them can act as the user. So we don't write them to a normal file, we use the platform's encrypted keychain. On iPhone that means the **iOS Keychain** (encrypted by the OS itself), and on Android it means **EncryptedSharedPreferences** (hardware-backed encryption when the phone supports it). Our `StorageService` is a small wrapper that reads/writes through these APIs so the rest of the app doesn't have to know which platform it's on.

**When data flows in and out:**
- We **never** store password,  only the short-lived tokens the backend gives us after a successful login.
- When the access token expires (1 hour), the backend replies with a "401 Unauthorized". The app catches this, uses the refresh token to silently get a new access token, and retries the request and the user never notices.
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
Behind the scenes Flutter uses the platform's built-in lightweight settings store `SharedPreferences` on Android and `NSUserDefaults` on iOS. We wrap both behind a single `PreferencesService` so the rest of the app just calls things like `prefs.themePreference` without caring about the platform. The only data types we save here are strings, booleans, and small numbers, anything more complex belongs in Hive or SQLite.

**When data flows in and out:**
- These settings **survive logout** because they belong to the phone, not the user (e.g. dark mode shouldn't reset every time you log out).
- They **stay until cleared** there's no automatic expiry.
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
Images live in the app's private folder on the phone (`getApplicationDocumentsDirectory()`), so they're invisible to other apps and to the user's photo gallery. Filenames are timestamped (e.g. `1640995200000000.jpg`) so two images picked at the same moment can't accidentally overwrite each other. A small `FileStorageService` is the only thing that talks to the disk the rest of the app just asks for paths.

**When data flows in and out:**
- User picks an image for a new product → it's copied into `post_drafts/`.
- User hits POST offline → those images are moved into `pending_posts_images/{postId}/` so they can wait safely.
- Upload succeeds → images deleted from the phone (the backend now has them).
- Upload fails → images stay in the pending folder for the next retry.
- User uploads a payment receipt → a copy is also kept in `payment_proofs/` as a personal backup.

**Why disk and not a database:**
- Images are big and binary databases get slow and bloated when used as image storage.
- Mobile platforms expect media files to have actual file paths (for sharing, attaching to emails, etc.).
- Storing them on disk and only keeping the *path* in the database is the standard pattern.




## Kotlin

### 1. Product Creation Drafts (File System)

When the user starts creating a new product post but does not finish it, the app saves the progress locally so the user can continue later without losing previous work.

- **What it stores:** Raw text content such as product title and description inside a private file named: product_draft.txt

- **How it works:** We implemented a DraftManager class that performs direct file I/O operations. It writes the form fields into a single file located in the app's internal storage (context.filesDir). When the user returns to the Post Product screen, the app reads the file and automatically pre-fills the saved fields.

- **Why File System:** Using a simple text file is an efficient solution for storing one temporary and unstructured draft. It avoids filling the database with incomplete products and guarantees the data remains available even if the app is closed unexpectedly.

- **Implemented by**
Ximena Lopez 

### 2. Visited Products Cache (Room Database)

To support Offline Mode, the app automatically stores every product the user explores in a local relational database.

- **What it stores:** Full product metadata, including:

  - Product ID  
  - Title  
  - Description  
  - Price  
  - Category  
  - Condition  
  - Location  
  - Seller ID  
  - Timestamp of the last visit  

- **How it works:** Every time a user opens a product detail screen, the `ProductRepository` executes a `saveProductLocally` task. This process maps the network product object into a `ProductEntity` and inserts it into the Room database.

- **Why Room:** Room allows structured local queries such as filtering by category or searching by title while the user is offline. It works as a local mirror of the backend catalog for previously visited products.


- **Implemented by**
Ximena Lopez 

### 3. UI & Filter Preferences (SharedPreferences)

The app remembers the user's interface choices and filtering state to provide a consistent experience across different sessions.

- **What it stores:**

  - Last selected category in the Catalog  
  - Preferred visualization mode (**Grid** vs **List**)  

- **How it works:** We implemented a `UserPreferencesManager` that uses **SharedPreferences** (Key-Value storage). It saves the selected category as a string and the preferred view mode as a boolean every time the user changes these settings.

- **Why SharedPreferences:** For lightweight data such as filters and interface settings, SharedPreferences is faster and easier to manage than a database. It ensures that if the user filters by **Electronics** and closes the app, the same preference remains active when returning later.

- **Implemented by**
Ximena Lopez 

### 4. Favorite Products (Room Database)
When the user saves products to favorites, the app stores them locally in a Room database. This allows the Favorites screen to display saved products even when there is no internet connection.

- **What it stores:** Full product metadata including the product ID, title, description, price, category, condition, location, seller ID, and a boolean field that indicates whether the product is marked as a favorite.
- **How it works:** Every time the user adds or removes a favorite, the ProductViewModel calls markAsFavorite or unmarkAsFavorite on the ProductDao, updating the local Room database. When the Favorites screen loads, it first tries to fetch from the API and if that fails due to no connection, it reads from Room instead.

- **Why Room:** Favorites are structured data that need to persist between sessions and be queryable offline. Room allows filtering and retrieving favorite products efficiently without depending on the backend.


**Implemented by:** María Juliana Ballesteros

### 5. Search History (DataStore)
When the user searches for something in the Home screen, the search query is saved locally using DataStore. The next time the user taps the search bar, their previous searches appear as suggestions.

- **What it stores:** A list of up to 5 recent search queries, stored as a pipe-separated string.

- **How it works:** We implemented a SearchPreferences class that uses DataStore (key-value storage). Every time the user presses search, the query is saved. When the user taps the search bar, the history is loaded and displayed as a dropdown list below the search bar.
- **Why DataStore:** Search history is lightweight, unstructured data that doesn't need relational queries. DataStore is the modern replacement for SharedPreferences in Android and handles asynchronous reads and writes safely without blocking the main thread.
**Implemented by:** María Juliana Ballesteros

### 6. Store Creation Draft (File System)
When the user starts filling in the Create Store form but exits without submitting, the app saves the draft locally so the fields are pre-filled when the user returns.
- **What it stores:** Store name, description and category, saved as a JSON file named `store_draft.json` in the app's internal storage.
- **How it works:** We implemented a `StoreLogger` class that writes the form fields to a JSON file in `context.filesDir` every time the user types. When the user reopens the Create Store screen, the app reads the file and automatically restores the saved fields. If the store is created successfully, the draft is deleted.
- **Why File System:** Using a JSON file is an efficient solution for storing one temporary draft. It avoids filling the database with incomplete store data and guarantees the information is available even if the app is closed unexpectedly.
- **Implemented by:** María Juliana Ballesteros

### 7. Trending Categories (DataStore)
When the user opens the Home screen with an internet connection, the trending categories are saved locally using DataStore. If the user later loses connection, the categories are still displayed.
- **What it stores:** A list of trending categories with their names and counts, stored as a pipe-separated string.
- **How it works:** We implemented a `TrendingCategoriesPreferences` class that uses DataStore. Every time the app successfully fetches trending categories from the API, it saves them. When the API call fails due to no connection, the app reads the last saved categories from DataStore instead.
- **Why DataStore:** Trending categories are simple key-value data that don't need relational structure. DataStore handles async operations safely and is more reliable than SharedPreferences for this use case.
- **Implemented by:** María Juliana Ballesteros

### 8. User Credentials, Session Data and Pending Changes (EncryptedSharedPreferences)

When the user logs in, their tokens and profile information are stored securely on the device so the app can restore the session without asking for credentials again. If the user edits their profile while offline, those changes are also saved here and synced when the connection returns.

**What it stores:**
- Access token and refresh token (JWT)
- User profile fields: ID, email, first name, last name, major, phone number
- Biometric login preference
- Pending profile changes: first name, last name, major, and phone number, along with a flag indicating whether there are unsynchronized changes

**How it works:**
All reads and writes go through a single SessionManager class backed by AES256 encryption. When the user edits their profile without internet, EditProfileViewModel saves the new values as pending and updates the local cache immediately so the Profile screen reflects the changes right away. When the user opens the Profile screen again with internet, ProfileViewModel detects the pending changes in its init block and sends them to the backend automatically before loading the profile.

**Why EncryptedSharedPreferences:**
Tokens are sensitive. Storing them in plain SharedPreferences would leave them readable by anyone with access to the device. AES256 encryption ensures the data is protected at rest. For profile changes, using the same storage keeps the sync logic simple since the data is already there when the connection returns.

**Implemented by:** Santiago Pineda

---

### 9. User Listings Cache (Room Database)

When the user opens their Profile screen, the app saves their product listings locally in Room. If the connection drops, the Profile screen still shows their products instead of an empty screen or an error.

**What it stores:**
Full product metadata for each listing: ID, title, description, price, category, condition, location, seller ID, image URL, and timestamp.

**How it works:**
Every time the app successfully fetches the user's listings from the backend, it saves each one to Room through ProductDao. If the next fetch fails because there is no internet, the app reads from the local database instead and shows the cached results. The user sees their products either way.

**Why Room:**
Listings are structured data that need to persist between sessions. Room allows querying by seller ID so we can retrieve exactly the current user's products without pulling everything from the database.

**Implemented by:** Santiago Pineda

# Multi-Threading Scenarios

## Flutter

### Managed Multi-Threading Scenarios

#### **1. Pre-loading Home and Catalog data in the background** (raw `Future`)

**Feature:** When the app first opens, we want Home (recent products + trending categories) to feel instant. Instead of waiting until the user taps "Home", we start downloading that data in the background as soon as the app boots.

**How it works (in plain words):**
- The app launches and the splash/login screen appears.
- We tell Flutter: *"wait 2 seconds (so the splash can render comfortably), then download the trending categories AND the recent products **at the same time**, and quietly fill the cache."*
- If the network fails, no problem, the user never sees an error because they didn't ask for anything yet. It's a free optimization.

**Where to find it:**
- File: `lib/core/services/prefetch_service.dart`
- Method: `PrefetchService.warmHomeCaches()`
- Triggered from: `lib/main.dart` line 39, right after `runApp()`

**The Future pieces we use here (and why this counts as "raw Future"):**
- `Future.delayed(2 seconds)` → "wait 2 seconds before starting"
- `.then(...)` → "when the wait is done, run this next step"
- `Future.wait([call A, call B])` → "run both API calls at the same time and wait for both to finish"
- `.catchError(...)` → "if anything goes wrong, log it and move on, don't crash"
- `Future.value(true)` → "return an already-finished Future" (used in `PrefetchService.isEnabled()`)

We deliberately did NOT use `async/await` here. The whole point was to show how Futures chain together using `.then` / `.catchError`, the building blocks that `async/await` hides under the hood.

**Why this matters:** By the time the user logs in and lands on Home, the data is already in the local cache. The screen feels instant.

---

#### **2. Saving things "in the background" with `.then` / `.catchError`** (Future + handler)

There are moments where the app needs to save something, but the user shouldn't have to wait for it. Two examples:

**Feature A - Remembering catalog filters between sessions**

When the user picks a filter in the Catalog (e.g., "Books" + "Lowest Price"), we save that choice to disk so next time they open the app the filter is still applied.

- File: `lib/features/catalog/viewmodels/catalog_viewmodel.dart`, method `_persistFilters` (lines 257-269)
- What we do: call `PreferencesService.setLastCatalogFilters(...)` and chain `.then(...)` to log "saved" and `.catchError(...)` to log "save failed". We do NOT block the UI waiting for the disk write.
- Why handler-style and not `await`? The user already sees their filter applied on screen. Making them wait for a disk write would feel sluggish for zero benefit. `.then/.catchError` is the idiomatic Dart way of saying *"do this in the background, but at least log errors so we don't lose them silently."*

**Feature B - Uploading a new product (multipart POST with images)**

When the user hits "POST" on a new listing, we send the product info + images to the backend.

- File: `lib/core/services/api_service.dart`, method `createPost` (lines 238-253). Same pattern in `updateAvatar` (lines 548-563) for avatar uploads.
- Why mixed style? The method has two phases:
  1. **Setup phase** (read the auth token, read each image file, build the request) → uses `await` because each step needs the result of the previous one.
  2. **Send phase** (actually upload the request and read the response) → uses `.then(...)` to convert the response into `true/false`, and `.catchError(...)` to turn network errors into a graceful `false` instead of an unhandled exception.

**Why this matters:** Splitting setup and send like this makes each phase use the simplest tool for the job, and the `.catchError` guarantees the calling ViewModel never crashes on a flaky network.

---

#### **3. The everyday pattern: `async/await` mixed with handlers**

Most ViewModels combine the two: `async/await` to read top-to-bottom for human-friendly logic, and the handler style for things we don't want to block on. A few real examples in AndesHub:

**Home - loading two things at the same time** (`lib/features/home/viewmodels/home_viewmodel.dart`, lines 57-87)

`HomeViewModel.loadHomeData()` needs to fetch both recent products and trending categories. Instead of doing them one after the other (slow), we kick off both at the same time and then await each:

```dart
final productsF  = _apiService.getRecentProducts();    // starts immediately
final trendingF  = _apiService.getTrendingCategories(); // starts immediately, in parallel
final items     = await productsF;
final trending  = await trendingF;
```

Both API calls run in parallel. The Hive cache write at the end (`HiveService.putRecentListings(items)`) is fire-and-forget, no `await`, because the screen already has the data.

**Login - strict step-by-step order** (`lib/features/auth/viewmodels/auth_viewmodel.dart`, lines 39-75)

Login is the opposite case: each step depends on the previous one (login → save token → save refresh token → save email → cache user object), so it's pure `async/await`, top to bottom.

**Create Product - happy path + offline fallback** (`lib/features/post/viewmodels/post_viewmodel.dart`, lines 123-177)

`PostViewModel.createPost()` uses `async/await` for the normal upload, and a `try/catch` around it. If the upload throws (no internet), the `catch` block routes the data into `_enqueueCurrentDraft(...)` which saves the draft to Hive so it can be retried later.

**Catalog - parallel with `Future.wait`** (`lib/features/catalog/viewmodels/catalog_viewmodel.dart`, lines 140-195)

`CatalogViewModel.loadProducts()` uses `Future.wait([...])` to fetch products and trending in parallel, with a conditional inclusion (only fetch trending if we don't already have it).


---

#### **4. `Stream`: telling the whole app "your draft was just published"** 

**Feature:** When the user creates a product offline, AndesHub saves it to a queue. When WiFi comes back, the queue flushes in the background. We need to show a SnackBar that says *"1 pending item was published"*, but that SnackBar lives at the root of the app, not inside the screen that did the upload.

**The problem with using normal state (Provider/ChangeNotifier):** Provider re-broadcasts on *every* state change. That would make the SnackBar appear multiple times for the same event. We want a *one-shot notification*, not a state change.

**The solution: a custom event bus built on top of `StreamController.broadcast()`.**
- File: `lib/core/services/queue_events.dart`
- We define three event types: `PostQueued` (a draft was just saved), `PostsFlushed(count)` (N drafts were just uploaded), `ViewsFlushed(count)` (N analytics events were sent).
- Anyone in the app can do `QueueEventBus.instance.emit(PostsFlushed(3))` to broadcast.
- Anyone in the app can subscribe with `QueueEventBus.instance.stream.listen(handler)`.

**Who emits events:**
- `PostViewModel.createPost` emits `PostQueued` when offline (`post_viewmodel.dart` line 210)
- `PostViewModel.flushPendingPosts` emits `PostsFlushed(count)` (line 253)
- `ApiService.flushPendingViews` emits `ViewsFlushed(count)` (`api_service.dart` line 371)

**Who listens:** A single `StreamSubscription` lives in `_NetworkSyncListener` inside `lib/main.dart` (lines 175-211). It listens for the lifetime of the app and shows a SnackBar through the root `ScaffoldMessenger`. The subscription is cancelled in `dispose()` so we don't leak memory.

**Bonus Stream usage connectivity:** `ConnectivityViewModel` (`lib/core/viewmodels/connectivity_viewmodel.dart`) listens to `Connectivity().onConnectivityChanged`, which is itself a Stream emitted by the `connectivity_plus` plugin. Every time the device gains/loses network, the ViewModel updates `isOnline`. When it transitions from offline to online, `_NetworkSyncListener` triggers `_flushAllQueues()`.

**Why this matters:** Streams are perfect for "events that happen and are then gone" (like notifications). They decouple the producer (the queue flusher) from the consumer (the SnackBar) so neither has to know about the other.

---

#### **5. `Isolate` (via `compute`) running heavy parsing on a separate thread**

**The problem:** Dart runs everything on a single thread by default. So when the catalog API returns a JSON with hundreds of products, calling `jsonDecode` + building Listing objects can take hundreds of milliseconds. That's enough to drop frames and make scrolling stutter on cheaper Android phones.

**The solution: send the heavy work to a "second thread" using Flutter's `compute()` helper.** Behind the scenes, `compute` spawns an `Isolate` (Dart's word for a separate thread with its own memory), runs the function there, and ships the result back.

**Important rule about isolates:** the function we send must be **top-level** (not a method of a class), and the data we send/receive must be plain (no Flutter handles, no Hive references). All our isolate functions live in one file: `lib/core/isolates/json_isolates.dart`.

**Feature A Parsing the catalog list**
- Function: `parseListingMaps(String body) → List<Map<String, dynamic>>`
- Caller: `ApiService.getProducts` (`api_service.dart` line 179)
- Why? The catalog can return hundreds of listings with nested seller info. Parsing on the main thread caused visible stutter.

**Feature B Parsing products into typed `Listing` objects (Home, Favorites, "My Listings")**
- Function: `parseListings(String body) → List<Listing>`
- Callers: `getRecentProducts` (Home, line 433), `getUserProducts` (Profile / My Listings, line 461), `getFavorites` (Favorites screen, line 702)
- Bonus: in `getRecentProducts` we also warm the `listingDetailCache` LRU with the parsed Listings, so tapping into Product Detail is instant.

**Feature C Decoding the JWT on the Profile screen**
- Function: `decodeJwtPayload(String token) → Map<String, dynamic>?`
- Caller: `ProfileViewModel._loadUserFromToken` (`profile_viewmodel.dart` line 203)
- Why? Decoding a JWT means: base64-url-decode → utf8-decode → jsonDecode. Doing this on the main thread every time the user opens Profile delayed the first frame of the screen.

**Why this matters:** Isolates give us *true parallelism*. The cost of spawning one isn't worth it for tiny payloads, but for the catalog and JWT decode it keeps the UI buttery-smooth.

## Kotlin

#### **1. Parallel Loading of Catalog Data (Optimized Fetching)**
- **Feature:** When the user enters the Catalog or Home screen, the app fetches the full list of products and the trending categories simultaneously.
How it works (in plain words): Instead of waiting for the product list to finish before starting the categories request (which would double the waiting time), we launch both tasks at the exact same time. The code only continues once both requests are complete. We use a "supervisor" approach so that if the trending categories fail, the product list still loads successfully, ensuring a resilient user experience.
- **Where to find it:** File: app/src/main/java/com/andeshub/ui/product/ProductViewModel.kt

- **Method:** getProducts()

- **Technique:** supervisorScope + async / await + Dispatchers.IO.

- **Why it matters:** This significantly reduces the initial loading time by roughly 50%. It maximizes network bandwidth and ensures the UI remains responsive while two heavy network operations happen in parallel.

- **Implemented by**
Ximena Lopez 


#### **2. "Fire-and-Forget" Background Persistence & Analytics**
- **Feature:** Recording a product visit (BQ3) and saving it to the local Room database instantly without blocking screen navigation.

- **How it works (in plain words):** When a user taps on a product, the app needs to do three things: open the detail screen, save the product to the local database for offline use, and notify the backend for analytics. We use a "fire-and-forget" pattern where we launch the persistence and analytics tasks in a background thread pool. The app doesn't wait for these to finish; it immediately pushes the user to the next screen while the heavy work completes silently in the background.

- **Where to find it:** File: app/src/main/java/com/andeshub/ui/product/ProductViewModel.kt

- **Method:** recordProductView()

- **Technique:** Nested launch(Dispatchers.IO) blocks.

- **Why it matters:** This ensures a zero-lag transition between the list and the detail view. The user never feels a "stutter" or delay caused by database I/O or analytic network requests.

- **Implemented by**
Ximena Lopez 

#### **3. Non-Blocking Local Draft Persistence**

- **Feature:** Automatically saving the "Post Product" form data to a physical file as the user types.

- **How it works (in plain words):** Every time the user types a character in the title or description fields, the app saves a draft. Since writing to a physical file on disk is a "blocking" operation that can cause UI frames to drop, we offload every save operation to the IO thread pool. This happens thousands of times during a typing session, but the UI remains at a smooth 60 FPS because the main thread is never involved in the disk writing.

- **Where to find it:** File: app/src/main/java/com/andeshub/ui/product/PostProductScreen.kt (Trigger) and ProductViewModel.kt (Method: saveDraft).

- **Technique:** launch(Dispatchers.IO) + DraftManager.

- **Why it matters:** It provides a "safety net" for the user (never losing data) without sacrificing the performance or fluid feel of the text editors.

- **Implemented by**
Ximena Lopez 

#### **4. Asynchronous State Synchronization (IO to Main)**

- **Feature:** Safely updating the screen once background operations like "Buy Now" or "Post Item" are finished.

- **How it works (in plain words):** Android rules forbid updating the UI from a background thread. When we perform a heavy operation (like uploading an image for a new post), we use the IO dispatcher. However, once the server responds, we must "jump back" to the Main thread to show the success message or navigate away. We use structured concurrency to handle this context switching safely, ensuring the data flows from the background to the UI without crashes.

- **Where to find it:** File: app/src/main/java/com/andeshub/ui/product/ProductViewModel.kt

- **Method:** createProduct() and getWhatsAppContactUrl().

- **Technique:** withContext(Dispatchers.Main) or viewModelScope default context.

- **Why it matters:** This prevents "IllegalStateExceptions" and thread-related crashes, ensuring that the UI always receives its updates on the correct thread.

- **Implemented by**
Ximena Lopez

#### 5. Parallel data loading on the Home screen (async/await with Dispatchers)

**Feature:** When the user opens the Home screen, the app needs to fetch two things at the same time: the product list and the trending categories. Instead of doing them sequentially, both requests run in parallel on background threads.

**How it works:**
- The app launches `viewModelScope.launch(Dispatchers.Main)` to start the coroutine on the main thread.
- Inside, two `async(Dispatchers.IO)` blocks are created simultaneously — one for `api.getProducts()` and one for `api.getTrendingCategories()`. Both run in parallel on IO threads, which are designed for network and disk operations.
- The coroutine suspends with `.await()` until both results are ready, then switches back to the main thread using `withContext(Dispatchers.Main)` to update the UI state.

**Where to find it:**
- File: `HomeViewModel.kt`
- Method: `loadData()`

**The coroutine pieces used here:**
- `viewModelScope.launch(Dispatchers.Main)` → starts the coroutine on the UI thread
- `async(Dispatchers.IO)` × 2 → runs both API calls in parallel on background threads
- `.await()` × 2 → suspends until both results are ready without blocking the main thread
- `withContext(Dispatchers.Main)` → switches back to the main thread to update the UI safely

**Why this matters:** Running both requests in parallel cuts the loading time roughly in half compared to doing them sequentially. The UI thread is never blocked, so the screen remains responsive while data loads in the background.

### 6. Authentication flows (viewModelScope + withContext + coroutineScope + async)

**Feature:** When the user logs in, registers, or authenticates, the app handles 
the network call without freezing the UI, demonstrating three different 
coroutine patterns in the same ViewModel.

**How it works:**

login() and register() use viewModelScope.launch to start on the Main thread, 
then withContext(Dispatchers.IO) to move the network call to a background thread. 
This is the "one IO and one Main" pattern: UI updates happen on Main, 
network work happens on IO, and the switch between them is automatic.

nfcLogin() goes further. Inside the withContext(Dispatchers.IO) block, 
it opens a coroutineScope and launches two async tasks simultaneously: 
one makes the network request and the other reads the local user cache. 
Both run in parallel on IO threads. The coroutine waits for both with await() 
before continuing. If the network call fails due to no internet, the catch block 
checks whether a cached user exists and restores the session from local data 
instead of showing an error.

**The three patterns covered:**
- viewModelScope.launch → coroutine tied to the ViewModel, cancelled automatically 
when the screen closes (coroutine with a dispatcher)
- withContext(Dispatchers.IO) inside viewModelScope.launch → one IO and one Main
- coroutineScope with two async blocks inside withContext(Dispatchers.IO) → 
multiple nested coroutines using IO

**Where to find it:**
- File: AuthViewModel.kt
- Methods: login(), register(), nfcLogin()

**Implemented by:** Santiago Pineda

# Caching Strategies

## Flutter

### Managed Caching Scenarios

#### **1. Image cache on disk** (`CachedNetworkImage` + a custom `CacheManager`)

**Feature:** Every screen that shows product photos, user avatars, or payment receipts uses a cached image widget so we only download each image *once*. After the first download, the image is saved to the phone and reused, even after closing and reopening the app.

**How it works (in plain words):**
- We use the `cached_network_image` package, but we configure it with our own custom "cache manager" so all images across the app share the same storage area.
- When a screen asks for `image.com/product123.jpg`:
  1. The cache manager checks the phone's storage. If the image is there and still fresh (less than 30 days old), it loads instantly, no internet needed.
  2. If it's not there, it downloads it, saves a copy, and shows it.
  3. While downloading, we show a small spinner. If the download fails, we show a placeholder icon.
- This is exactly what powers the **"see recently viewed products offline"** feature in the connectivity section.

**Where to find it:**
- File: `lib/core/cache/image_cache_manager.dart`
- Class: `AndesHubImageCacheManager` (singleton)

**The 3 settings we tuned:**
```dart
Config(
  'andesHubImages',                       // 1. unique cache name
  stalePeriod: Duration(days: 30),         // 2. how long an image stays "fresh"
  maxNrOfCacheObjects: 400,                // 3. how many images we keep at most
)
```

- **`'andesHubImages'`** is just a label so our cache doesn't get mixed with caches from other Flutter packages. Think of it like naming your folder so nothing else writes there by accident.
- **`stalePeriod: 30 days`** means an image is considered "still good" for 30 days after download. After that, the next time it's needed we re-download a fresh copy. We picked 30 days because product images rarely change visually and most students browse the app over multi-week periods (especially when offline between buildings).
- **`maxNrOfCacheObjects: 400`** caps the cache at 400 images so it doesn't grow forever and fill the phone. When we hit 400, the oldest one gets deleted to make room. 400 covers a normal user's browsing history while staying under ~100 MB on disk.

**Where it's used (8 screens):**
- Home (`features/home/views/home_view.dart` line 387) - recently-added product grid
- Catalog (`features/catalog/views/catalog_view.dart` line 790) - product grid
- Favorites (`features/favorites/views/favorites_view.dart` line 196) - favorited products
- Product Detail (`features/catalog/views/product_detail_view.dart` lines 170, 381) - main product image + seller avatar
- Seller Profile (`features/catalog/views/seller_profile_view.dart` lines 189, 281) - avatar + their listings
- Profile (`features/profile/views/profile_view.dart` line 389) - current user's avatar
- Settings (`features/profile/views/settings_view.dart` line 329) - avatar in settings
- Complete Payment (`features/payments/views/complete_payment_view.dart` line 215) - product preview during checkout

**Why this matters:** Without this cache, every time the user scrolls Home → Catalog → Product Detail → back to Home, we'd re-download the same images, wasting their data plan and making the app feel slow. With it, after the first browse the app feels instant *and* works without internet.

---

#### **2. LRU cache in memory** (`LruCache<K, V>` - three different uses)

**What is an LRU cache?** "LRU" stands for **Least Recently Used**. Imagine a small box that fits 30 items. When the box is full and you want to add a new item, you throw out the one you haven't touched in the longest time. Every time you grab an item from the box, you move it to the top so it's "recent" again. That's all it is: a fixed-size box that keeps the things you use most often.

We built our own LRU cache in `lib/core/cache/lru_cache.dart`. It uses a `LinkedHashMap` (a map that remembers the order things were added). The trick: every time you `get(key)`, we remove and re-insert the entry, which moves it to the end of the order. The "least recently used" item is always at the front, so when we need to evict, we drop the front. The constructor takes:
- `maxSize`: how many items fit in the box (must be > 0).
- `onEvict` (optional): a callback that runs whenever something gets thrown out. We use this for the "save it to disk before throwing it away" trick (see below).

We use this LRU cache in three different places, each solving a different problem:

**Use A: Remembering already-parsed product objects** (Home → Product Detail)
- File: `lib/core/services/api_service.dart` lines 17-19
- Instance: `listingDetailCache = LruCache<String, Listing>(maxSize: 30)`
- The problem it solves: When the user taps a product on Home, we'd normally have to re-fetch and re-parse the JSON. Instead, after we load the Home feed, we save each parsed Listing in the LRU (`getRecentProducts`, line 437). Tapping into Product Detail finds it instantly in RAM, no parsing needed.
- Why size = 30? A typical browsing session opens 5-10 products. 30 gives plenty of headroom without bloating memory.

**Use B: Product stats with a "spill to disk" trick** (Product Detail screen)
- File: `lib/core/services/api_service.dart` lines 21-27
- Instance: `productStatsCache = LruCache<String, Map<String, dynamic>>(maxSize: 50, onEvict: (id, stats) → save to Hive)`
- This one is the most interesting: when the LRU is full and has to throw out an old item, the `onEvict` callback **saves it to Hive (disk) instead of just deleting it**. So we get the speed of a memory cache with the safety of disk persistence.
- Reading is layered (3 tiers): first check the LRU (super fast), if miss try the network (fresh), if that fails fall back to Hive (offline survival). Every step also warms the upper layers.
- Why size = 50? Each stats entry is tiny (under 200 bytes), so 50 still fits in less than 10 KB of RAM.

**Use C: Speeding up the catalog category sort** (Catalog screen)
- File: `lib/features/catalog/viewmodels/catalog_viewmodel.dart` line 42
- Instance: `_trendingLookup = LruCache<String, bool>(maxSize: 20)`
- The problem it solves: every time the catalog rebuilds, the `sortedCategories` getter has to figure out which categories are "trending" and which aren't. Instead of recomputing on every build, we cache the boolean answer ("is this category trending? yes/no") in the LRU.
- The cache is cleared (`_trendingLookup.clear()` in `loadTrending()`, line 94) whenever fresh trending data arrives, so it never serves stale info.
- Why size = 20? There are 16 product categories. We need 20 to fit both positive (`'category'`) and negated (`'!category'`) lookups with headroom.

**Why we built our own instead of using a package:** The `onEvict` callback (which powers the "spill to Hive" pattern in Use B) isn't available in popular LRU packages like `quiver`. Building our own (under 50 lines of code) gave us that capability with zero extra dependencies.

---

#### **3. Flutter's decoded-image RAM cache** (`PaintingBinding.imageCache`)

**The problem:** Even after an image is downloaded and saved on disk, Flutter still has to *decode* it (turn the JPEG/PNG file into raw pixels) every time it's drawn on screen. This decoding is fast but not free. To avoid doing it over and over, Flutter automatically keeps recently-decoded images in a RAM cache.

**What we did:** We tuned this cache at startup to fit our app's image style. By default Flutter allows 1000 entries and 100 MB. Our product hero images are big (1200 pixels wide), so when decoded each one takes about 5 MB of RAM. Five of those already fills 25 MB, and the default 100 MB ceiling started thrashing when scrolling between Home and Product Detail.

So in `lib/main.dart` lines 25-27, before `runApp()`, we do:

```dart
PaintingBinding.instance.imageCache
  ..maximumSize = 200          // up to 200 decoded images
  ..maximumSizeBytes = 150 * (1 << 20);  // up to 150 MB of decoded pixels
```

- We **lowered the count** from 1000 → 200 because a typical screen only shows around 20 images and 200 covers normal scroll-back. Holding 1000 is wasteful for our use case.
- We **raised the byte ceiling** from 100 MB → 150 MB so big product photos don't push smaller useful images out of the cache too fast.

**The 3 layers working together:**
1. **In RAM (decoded pixels)** → `PaintingBinding.imageCache`. Fastest, but volatile (lost on app close).
2. **On disk (compressed JPEG/PNG)** → `AndesHubImageCacheManager`. Slower than RAM but persists across restarts.
3. **On the network (origin server)** → only used if the image isn't in either cache.

**Why this matters:** With only the disk cache, every scroll-back would re-decode the JPEG, which causes micro-stutters. With both caches tuned, scrolling Home → Product Detail → Home feels instant.

---

#### **4.Seller order data cached in Hive**

Orders fetched for a product are persisted in a dedicated Hive box (`product_orders_box`) using the same envelope pattern as product stats: the API response list is stored alongside a `_cached_at` timestamp so we always know how stale the data is.

The two methods added to `HiveService`:

`putProductOrders(productId, orders)` — saves the list + timestamp.
`getProductOrders(productId)` — returns the list and when it was last fetched, or null if never cached.
The box is cleared on logout (via `wipeUserScoped`) so a different seller account never sees another user's order data. Max lifetime of the cache is effectively the session — it refreshes every time the detail screen is opened with a working connection.

The payment proof image follows the existing image cache strategy: `CachedNetworkImage` + `AndesHubImageCacheManager` (30-day stale period, 400-image cap), so no extra work was needed there.

**Why this matters:** It allows to fast render the images and the components, even having them available without internet.

## Kotlin

#### 1. Image cache store (Coil)

**Feature:** Every screen that shows store logos or product images uses Coil's built-in caching so images are only downloaded once. After the first download, the image is saved in memory and on disk, and reused even after navigating between screens.

**How it works:**
- We use Coil's `AsyncImage` composable across the app. Coil automatically handles two cache layers:
  - **Memory cache:** decoded images are kept in RAM so scrolling back to a previously seen image is instant.
  - **Disk cache:** compressed images are saved to the device storage so they survive app restarts and work without internet.
- When a screen requests an image URL, Coil checks the memory cache first, then the disk cache, and only goes to the network if neither has it.

**Where it's used:**
- `StoreScreen.kt` — store logo displayed as a circular image
- `CreateStoreScreen.kt` — logo preview after the user picks one from the gallery
- `LandingPageScreen.kt` — product images in the Recently Added grid

**Why Coil:** Coil is the recommended image loading library for Android with Jetpack Compose. It integrates natively with Kotlin coroutines and handles caching, error states, and placeholders out of the box without any manual configuration.

**Implemented by:** María Juliana Ballesteros

---

#### 2. Search results LRU cache (HomeLruCache)

**Feature:** When the user searches for a product in the Home screen, the result is stored in an in-memory LRU cache. If the user searches for the same term again, the app responds instantly without making a new network request.

**How it works:**
- We implemented a `HomeLruCache` object using Android's built-in `LruCache<String, List<Product>>`.
- The cache holds a maximum of **5 entries**. Each entry maps a search query string to its list of results.
- When the user searches:
  1. The app checks `HomeLruCache.get(query)` first.
  2. If a result exists (cache hit), it updates the UI immediately and skips the network call entirely.
  3. If the result is not cached (cache miss), it fetches from the API, stores the result with `HomeLruCache.put(query, products)`, and then updates the UI.
- The cache is scoped to the app session — it lives in memory and is cleared when the app is closed.

**Where to find it:**
- File: `HomeLruCache.kt`
- Used in: `HomeViewModel.kt`, method `search()`

**Parameters and decisions:**
- `maxSize = 5` — we chose 5 because a typical search session involves a small number of distinct queries. Keeping 5 entries covers normal usage while avoiding unnecessary memory consumption.
- **Key:** the search query string, normalized to lowercase and trimmed to avoid duplicate entries for the same search.
- **Value:** the full list of `Product` objects returned by the API for that query.

**Why LRU:** LRU eviction ensures the least recently used search result is dropped first when the cache is full, keeping the most relevant recent searches available in memory. This is more efficient than a simple map because it automatically manages memory without manual cleanup.

**Implemented by:** María Juliana Ballesteros

---

#### 3. Image Cache Store (Coil)

**Feature:** Every screen that displays product images or store logos uses Coil's built-in multi-layer caching. This ensures that once an image is downloaded, it is reused instantly without consuming extra data or battery.

**How it works:** We use Coil's `AsyncImage` across the entire application. Coil automatically manages two layers of caching:

- **Memory Cache:** Decoded images are kept in the RAM. This makes scrolling back up a list or navigating back to a previously seen product feel instantaneous.
- **Disk Cache:** The original compressed images are saved in the app's internal storage. This allows images to load even if the app is restarted or if the device is currently offline. When an image is requested, Coil checks RAM first, then Disk, and only makes a network request if the image is missing from both.

**Where it's used:**

- `ProductScreen.kt`: The main product image in the detail view.
- `LandingPageScreen.kt`: The grid of "Recently Added" products.
- `StoreScreen.kt`: The store's logo displayed at the top of the screen.

**Why Coil:** Coil is the industry-standard library for Jetpack Compose. It is built on top of Kotlin Coroutines, allowing it to handle image fetching and caching in the background without any manual configuration, which keeps the UI thread free for rendering.

- **Implemented by:** Ximena Lopez

---

#### 4. Product Stats LRU Cache (ProductCache)

**Feature:** When a user views a product's statistics (like view counts), the data is stored in a manual in-memory LRU cache. If the user opens the same product again during the same session, the stats appear instantly without an API call.

**How it works:** We implemented a custom `ProductCache` object using Android's `LruCache<String, ProductStats>`.

- The cache checks if the statistics for a specific `productId` already exist in memory.
- **Cache Hit:** If found, the ViewModel updates the UI immediately and skips the network request.
- **Cache Miss:** If not found, it fetches the data from the API and stores it in the cache for future use. This cache is "Session Scoped," meaning it lives in the RAM and is cleared when the application process is closed by the system.

**Where to find it:**

- File: `app/src/main/java/com/andeshub/data/local/ProductCache.kt`
- Used in: `ProductViewModel.kt`, method `loadProductStats()`.

**Parameters and Decisions (20% Rule):**

- **Dynamic Sizing:** Instead of a fixed number, we calculate the cache size as 20% of the available RAM (`maxMemory / 5`). This is a critical design decision to prevent Out of Memory (OOM) errors on devices with low resources.
- **Key:** The `productId` string is used as the unique identifier for each cache entry.
- **Value:** The `ProductStats` data object containing views and interaction data.
- **Why LRU:** The "Least Recently Used" algorithm ensures that the app only keeps the most relevant data in memory. When the 20% memory limit is reached, the oldest (least viewed) product stats are automatically removed to make room for new ones.

- **Implemented by:** Ximena Lopez

### 5. User session cache in memory (LruCache)

When the user logs in, their profile data is stored in an in-memory LRU cache inside AuthRepository so the app can serve it instantly without reading from disk every time.

**How it works:**
We use Android's built-in LruCache<String, CachedUser> with a max size of 1. When the user logs in, cacheUser() stores their data in the LRU. Every time the app needs the current user, getCachedUser() checks the LRU first. If nothing is found in memory, it falls back to SessionManager which reads from EncryptedSharedPreferences on disk.

**Parameters and decisions:**
- maxSize = 1 — only one user is logged in at a time, so one slot is enough
- Key: "current_user" — fixed key since there is always at most one active session
- Value: CachedUser object with id, email, firstName, lastName, major, phoneNumber

**Why LRU:**
LruCache gives a clean two-tier fallback: memory first, disk second. It also handles eviction automatically, so memory is never wasted even if the app runs for a long time.

**Where to find it:**
- File: AuthRepository.kt
- Methods: getCachedUser(), cacheUser(), clearCache()

**Implemented by:** Santiago Pineda

---

### 6. Image caching with Coil

The Profile screen uses Coil's AsyncImage composable to load store logos. Once downloaded, images are kept in memory and on disk so they don't need to be re-fetched when the user navigates back to the screen.

**Where it's used:**
- ProfileScreen.kt — store logos in the My Stores section

**Why Coil:**
Coil integrates natively with Jetpack Compose and handles memory cache, disk cache, error states and placeholders automatically without any extra configuration.

**Implemented by:** Santiago Pineda

# List of Implemented Features

### Authentication
- **Onboarding:** 3-slide intro with page indicators and navigation
- **Registration:** university email validation (`@uniandes.edu.co`), major autocomplete, password strength validation, phone number
- **Login:** JWT-based session with access/refresh tokens, password visibility toggle, pre-filled email from last successful login
- **Forgot Password:** request reset link by email
- **Auth Gate:** validates stored token on startup, auto-refreshes when expired, routes the user to onboarding / login / home as appropriate; full logout flow

### Home
- Hero banner with gradient overlay
- Trending categories carousel (fetched from API, populated with Material icons)
- Recent listings horizontal carousel (cached images, tap to detail)
- Stale-while-revalidate strategy: paints the cached snapshot instantly, then refreshes
- Background prefetch warms the Home cache on app start

### Catalog
- Product grid: 2-column layout, pull-to-refresh, loading/error states
- Search bar with text input
- Search history persisted locally (recent searches surface for autocomplete)
- Filters: category chips, condition chips, price sort (low/high), multi-filter bottom sheet with "clear all"
- Filter selection persisted across sessions
- Trending categories sorted to the top
- Location-based "Near you" section: products in the user's current campus building / nearby buildings (via GPS), with a freshness indicator (cached vs. live location)

### Product Detail
- Full product info: hero image, title, price, condition, description, building location
- Seller info: name, major, avatar; tap navigates to Seller Profile
- Owner-only badges: view count + favorites count visible only to the product owner
- Automatic view registration: registered ONLY when a non-owner opens the product (offline view events are queued and flushed on reconnect)
- Favorite toggle (heart icon, optimistic update with rollback on error)
- Buy Now: opens the payment flow (only enabled when online)
- Offline: shows cached product info with a banner explaining checkout is unavailable

### Post an Item
- Photo capture: camera or gallery, preview, remove (drafts persisted on disk so they survive app crashes / restarts)
- Form: title, description, category autocomplete, condition chips, building location autocomplete, price
- "Post as": choose between Personal Profile or one of the user's Stores (last choice remembered for next post)
- Full validation: required fields and character limits enforced
- Auto-navigate back to Home on successful submission
- Offline support: form is fully usable offline; on POST without internet the draft is queued (with images) and auto-published when WiFi returns

### Favorites
- Dedicated bottom-nav tab
- Grid of favorited products (cached locally for instant offline display)
- Optimistic add/remove with backend sync; rolls back if the API call fails

### Payments
- Complete Payment screen: receipt/screenshot upload from gallery, delivery option (pickup / other)
- Order creation against the backend, then receipt upload tied to the order
- Local copy of every receipt archived for the buyer's records
- Order Success screen on completion

### Profile
- Profile display: avatar, name, major, email
- My listings grid: 2-column, tap to detail
- Edit Profile: first/last name, major, phone number, optional password change, avatar upload from gallery (multipart upload)
- Settings screen (via gear icon)
- Delete listing: confirmation dialog, auto-removes from list
- Logout (resets every ViewModel + clears tokens, Hive boxes, draft files, and prefs)

### Settings
- Theme picker: Auto / Light / Dark (persisted)
- Edit Profile shortcut
- Manage listings (delete from here as well)
- Logout

### Navigation
- Bottom nav bar: 5 tabs: Home, Catalog, Post, Favorites, Profile
- Post tab opens as a full-screen modal dialog (returns to Home on success)
- IndexedStack preserves state across tab switches

### Connectivity & Offline (cross-cutting)
- Offline banner shown automatically when no network
- Recently viewed products + trending categories stay browsable offline
- Catalog filters work over the local cache when offline
- Buy Now and payment flow blocked offline (critical transaction)
- Product creation queued offline; auto-publishes on reconnect with user-facing confirmation SnackBar
- Reconnect listener also flushes queued analytics view events

### Core Services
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

### Design
- Context-aware theme: defaults to Auto (light 6 AM–6 PM, dark 6 PM–6 AM); user can override to Light or Dark in Settings
- Custom color scheme: gold/olive accents, Plus Jakarta Sans font, Material 3
- Consistent feedback: loading spinners, inline validation errors, snackbars, pull-to-refresh, offline banner

## Technical / Architectural Features
- RESTful API integration (NestJS backend)
- MVVM architecture (Provider + ChangeNotifier)
- Layered local storage (Secure Storage / SharedPreferences / Hive / SQLite / FileSystem)
- Three-tier caching (LRU memory cache → image disk cache → network)
- Multi-threading: `Future` / `Future` + handler / `async`/`await` / `Stream` / `Isolate` (via `compute`)
- Write-behind queues for offline post creation and analytics view events
- Stream-based event bus for cross-screen offline-sync notifications
- Optimistic UI with rollback (favorites add/remove)
- Stale-while-revalidate caching on Home and Favorites screens