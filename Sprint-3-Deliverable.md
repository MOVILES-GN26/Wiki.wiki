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
4. [Team Contributions Index](#sprint-3--team-contributions-index)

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

**Technical Implementation (Offline):**
- **ConnectivityViewModel** monitors WiFi state via `connectivity_plus` plugin
- **Hive boxes** store product snapshots: `_favoritesBox`, `_productStatsBox`, `_homeBox`
- **Home screen** queries `_homeBox` (trending categories) + `_productStatsBox` (recently viewed) when offline
- **Catalog screen** queries `_productStatsBox` and filters locally without backend calls
- **OfflineBanner** widget displays at top: "Offline · browsing local products"

**Behavior when WiFi returns:**
- **ConnectivityViewModel** detects state change from offline → online
- **Home screen** refreshes: backend call fetches fresh trending categories → update `_homeBox`
- **Catalog screen** refreshes: backend call fetches full product list → update `_productStatsBox`
- **New products** downloaded and cached; old local data merged with fresh backend data
- **Transitions are seamless:** User continues browsing, sees fresh data as it arrives
- **OfflineBanner** disappears when online
- **Background sync:** PrefetchService automatically refreshes trending + recent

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

**Technical Implementation (Offline):**
- **Local filtering logic** runs on `_productStatsBox.values` instead of making API calls
- **ConnectivityViewModel** detects offline state and switches to `isLocalFiltering = true`
- **Filter methods:** Category filter, price range filter, condition filter all work on cached data
- **Filter UI remains responsive** - no backend latency, O(n) complexity on local data
- **Filtering is client-side Dart:** `products.where((p) => p.category == selected).toList()`

**Behavior when WiFi returns:**
- **Filter state is preserved:** User's current filter selection remains active
- **Backend switches on:** Next filter interaction calls backend API instead of local cache
- **Fresh results:** Backend returns full product list matching filter criteria
- **Seamless transition:** User doesn't need to reapply filters, results update automatically
- **Local cache merges:** New backend results update `_productStatsBox` for future offline use
- **Disclaimer disappears** when connection is detected online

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

**Technical Implementation (Offline):**
- **ConnectivityViewModel** checks WiFi state: `_isConnected == false` blocks Buy Now
- **Buy Now button** set to disabled state with opacity 0.5
- **Tap handler** prevented: `onPressed: _isConnected ? buyNow : null`
- **Error message** displayed: **"You must be online to complete a purchase"**
- **Payment receipt upload** requires explicit connection check - `_isConnected` flag must be true
- No local queueing for payments (critical transaction, must verify with backend immediately)

**Behavior when WiFi returns:**
- **ConnectivityViewModel** detects state change from offline → online
- **Buy Now button** becomes enabled (opacity restored to 1.0)
- **OfflineBanner** disappears
- **Button becomes interactive:** User can now click Buy Now
- **Payment flow proceeds:** Upload receipt to backend with full transaction verification
- **Receipt validation:** Backend confirms payment before updating inventory
- **Success notification:** "Purchase complete! Receipt uploaded."
- **Error handling:** If upload fails after reconnect, user can retry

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

**Technical Implementation (Offline):**
- **Create Product form** is fully accessible offline - no restrictions
- **Draft auto-save** to `_pendingPostsBox` via `HiveService.enqueuePendingPost(post)` when user tries to POST without connection
- **POST/Publish button** is disabled when `_isConnected == false` (via ConnectivityViewModel)
- **Status tracking:** ViewModel sets `_status = PostStatus.queued`
- **QueueEventBus** emits `PostQueued` event to trigger SnackBar notification
- **Image preservation:** Draft images are moved to `/pending_queue/{postId}/` to protect them from being deleted

**Behavior when WiFi returns:**
- **ConnectivityViewModel** detects state change from offline → online
- **_NetworkSyncListener** triggers `_flushAllQueues()` automatically
- **flushPendingPosts()** retrieves all items from `_pendingPostsBox`
- **Sequential upload:** Each queued product is posted to backend with retry logic
- **Success:** Upon successful upload, post removed from `_pendingPostsBox` and draft images deleted
- **Failure:** If upload fails, post remains queued for next reconnect attempt
- **User notification:** SnackBar shows **"1 pending item was published."** or **"X pending items were published."**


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

## Kotlin


# Sprint 3 – Team Contributions Index

To keep the wiki organized, each member has an individual section/page with detailed implementations, evidence, screenshots, architecture decisions, and code explanations.

## Team Members

| Member | Detailed Section |
|--------|------------------|
| Ximena López | [Ximena López – Sprint 3 Details](link) |
| Member 2 Name | [Member 2 – Sprint 3 Details](link) |
| Member 3 Name | [Member 3 – Sprint 3 Details](link) |
| Member 4 Name | [Member 4 – Sprint 3 Details](link) |
| Member 5 Name | [Member 5 – Sprint 3 Details](link) |
| Member 6 Name | [Member 6 – Sprint 3 Details](link) |

---