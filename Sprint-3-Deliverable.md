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

**Technical Implementation:**
- **SQLite database:** `andeshub.db` stored via `sqflite` plugin with indexes on category, building_location, price
- **Lifecycle:** Listings cached for 30 days, then auto-purged via `purgeStaleListings()`
- **Hive boxes:** O(1) lookups for frequently accessed data

**Data Lifecycle:**
- On app startup when online: PrefetchService downloads fresh listings and insert/update in SQLite
- On catalog filter when online: Backend query updates `listings` table
- User opens product detail: Product auto-saved to `_productStatsBox` (Hive)
- Stale data: Automatic cleanup removes products older than 30 days
- On logout: Records persist (device-scoped, not user-scoped)

**Why SQLite + Hive:**
- SQLite supports complex queries (JOINs, WHERE) impossible with key-value stores
- Indexes enable fast searches even on 1000+ products
- Hive provides O(1) lookups for frequently accessed items
- ACID compliance ensures consistency

---

#### **Favorites Management** (uses Hive)

When the user marks products as favorites or browses the Favorites screen, the app stores and retrieves this information from a local Hive box.

**What it stores:**
- **Hive (_favoritesBox):** Products user marked as favorites (full product objects with metadata)

**Technical Implementation:**
- **Database:** Hive key-value store (embedded, on-device)
- **Access:** `HiveService.getFavorites()` for reads, `HiveService.addFavorite(product)` for writes
- **Performance:** O(1) lookups, no query overhead
- **Data model:** Each entry is a serialized Product object


**Data Lifecycle:**
- **On favorite:** Auto-saved to `_favoritesBox` immediately when user clicks heart
- **Offline access:** Favorites display instantly from Hive without any network call
- **On logout:** Cleared to protect privacy (user-scoped data)
- **Sync on reconnect:** Favorites sent to backend to update user's profile

**Why Hive:**
- Perfect for high-frequency reads (checking "is this favorited?")
- Fast writes (adding/removing favorites feels instant)
- No complex queries needed - just key lookups

---

#### **Product Creation Drafts** (uses Hive + FileSystem)

When the user creates a product offline or their POST request fails, the app saves the draft locally so it can be published automatically when WiFi returns.

**What it stores:**
- **Hive (_pendingPostsBox):** Product metadata for drafts queued to be published (title, description, price, category, images list)
- **FileSystem (pending_posts_images/{postId}/):** Actual product images in local storage
- **Hive (_pendingViewsBox):** View events queued for analytics sync

**Technical Implementation:**
- **Hive queue:** `HiveService.enqueuePendingPost(post)` saves draft metadata
- **FileSystem:** Images moved to `pending_posts_images/{postId}/` via `FileStorageService.movePostDraftsToPendingQueue()`
- **Lifecycle:** Queue persists until upload succeeds or user manually deletes
- **Auto-sync:** `_flushAllQueues()` triggered when WiFi returns, uploads all queued products

**Data Lifecycle:**
- **Draft creation:** Metadata saved to `_pendingPostsBox`, images copied to local folder
- **Images preserved:** Separate FileSystem storage prevents images from being deleted if app crashes
- **Upload success:** Post removed from `_pendingPostsBox` and images deleted from device
- **Upload failure:** Post remains queued for next reconnect attempt
- **User notification:** SnackBar shows "X pending items were published" after auto-sync


**Why Hive + FileSystem:**
- Hive for structured data (product metadata) - fast querying
- FileSystem for images - don't bloat database with binary data
- Separate storage allows retry without re-downloading images

---

#### **User Authentication & Credentials** (uses Secure Storage)

When the user logs in, tokens are stored securely so the app can authenticate future requests without asking for credentials again.

**What it stores:**
- **Secure Storage (access_token):** JWT for API authentication (expires in 1 hour)
- **Secure Storage (refresh_token):** Token for refreshing expired access token (expires in 7 days)
- **Secure Storage (lastLoginEmail):** Previously used email for login form convenience (no sensitive data)

**Technical Implementation:**
- **iOS:** Keychain (system-level encryption)
- **Android:** EncryptedSharedPreferences (hardware-backed if available)
- **Service class:** `StorageService` static methods (`getAccessToken()`, `saveAccessToken()`, `clearAllTokens()`)
- **Lifetime:** Persists across app restarts, cleared only on logout or "forget device"

**Data Lifecycle:**
- **Sensitive data only:** Never store passwords, only short-lived tokens
- **Auto-refresh:** When token expires, backend returns 401 and the app transparently refreshes
- **No offline access:** Tokens required for API calls, so users must have logged in at least once
- **Rotation:** Old token deleted immediately when new token issued


**Why Secure Storage:**
- Hardware-backed encryption on modern phones
- Survives app reinstall (stored in OS keychain, not app sandbox)
- Automatic token rotation on refresh

---

#### **App Settings and Preferences** (uses SharedPreferences)

When the user changes app settings or the app remembers their last filter, this information is stored persistently and device-wide.

**What it stores:**
- **SharedPreferences (themePreference):** auto/light/dark theme setting
- **SharedPreferences (onboardingCompleted):** Whether user saw tutorial
- **SharedPreferences (lastCatalogFilters):** Category, condition, price sort from last search
- **SharedPreferences (defaultStoreId):** Store user selected for "Post as"
- **SharedPreferences (lastKnownLocation):** GPS coordinates (device-scoped fallback)

**Technical Implementation:**
- **Platform:** SharedPreferences (Android), NSUserDefaults (iOS)
- **Service class:** `PreferencesService` singleton
- **Data types:** Strings, bools, ints (no complex objects)
- **Init:** Call `PreferencesService.init()` once on app startup


**Data Lifecycle:**
- **Survives logout:** Theme and onboarding are device-wide, not user-specific
- **Survives app reinstall:** Preferences shared across all users of that phone
- **No expiry:** Persists indefinitely until manually cleared
- **Device-scoped:** If two people use same phone, they share settings (by design)

**Why SharedPreferences:**
- Ultra-lightweight, no database overhead
- Perfect for simple settings (not suitable for complex data)
- Standard Flutter plugin, well-documented

---

#### **Payment Receipt Storage** (uses FileSystem)

When the user uploads a payment receipt for product purchases, the app stores a local copy for records and dispute resolution.

**What it stores:**
- **FileSystem (payment_proofs/):** Screenshots/receipts uploaded for payment verification
- **FileSystem (post_drafts/):** Images user picked for new listing but hasn't uploaded yet

**Technical Implementation:**
- **Location:** App's private documents directory (`getApplicationDocumentsDirectory()`)
- **Access:** `FileStorageService` static methods for file operations
- **Naming:** Timestamped filenames to avoid collisions (e.g., `1640995200000000.jpg`)
- **Permissions:** Private to app, not visible in photo gallery


**Data Lifecycle:**
- **Draft creation:** Image copied to `post_drafts/` when user picks it
- **Draft saved:** Images moved to `pending_posts_images/{postId}/` when offline POST fails
- **Upload success:** Images deleted from device after API confirms receipt
- **Upload failure:** Images remain in pending folder for retry on next reconnect
- **Manual delete:** User can delete draft via `FileStorageService.clearPostDrafts()`
- **Receipt records:** Kept in `payment_proofs/` for local backup and dispute resolution

**Why File System:**
- Large binaries (images) don't belong in databases, they belong on disk
- Media files need file paths for receipt verification and email attachment
- Prevents database bloat from storing binary image data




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

