# WIKI – Sprint 3: AndesHub Analytics, Performance & Persistence  
### Contributor: Ximena López

This section summarizes the features and technical strategies implemented by **Ximena López** during Sprint 3 for the Android version of **AndesHub**.

---

## a. Features Delivered

### Core Features (Improved / Maintained)
- Product management with list/grid visualization.
- Product detail screen with complete product information.
- Category-based browsing in Catalog.
- Favorites system with local and remote persistence.
- Product creation flow with advanced form handling.
- User profiles and store creation.
- Seller information visualization.

### New Features for Sprint 3
- **Analytics Pipeline:** Real-time tracking of navigation sources.
- **Offline Catalog:** Catalog remains usable without internet connection.
- **Automatic Draft Saving:** Product creation form is saved locally.
- **Persistent Filters:** Last selected category remains saved between sessions.
- **Checkout Protection:** Buy Now flow prevents invalid uploads during unstable connectivity.
- **Responsive Loading:** Multi-threaded loading of product data and categories.

---

## b. Business Question (BQ)

### Type 3 Business Question

**What percentage of product visits come from Home vs. Catalog vs. Favorites?**

### Objective

This business question helps determine which app section generates the most product discovery and engagement.

### Implementation

We implemented an analytics pipeline that captures the navigation source every time a user enters the Product Detail screen.

Tracked sources:

- Home
- Catalog
- Favorites

When a visit occurs, the mobile app sends an event through a POST request to the backend.

### Visualization

The backend analytics service was connected to **Power BI** through a Web Connector. The dashboard calculates visit percentages and visualizes the distribution among the three main entry points.

### Business Value

This insight allows future product decisions such as:

- Improving the Home screen if it drives most visits.
- Optimizing Catalog filters if Catalog dominates.
- Strengthening Favorites if users frequently return through saved products.

---

## c. Eventual Connectivity Strategies

Our connectivity strategy was designed to ensure a stable user experience even under unstable university WiFi conditions.

### 1. Offline Catalog with Local Filtering

When internet is unavailable, the app automatically falls back to Room local storage.

Users can still:

- Browse previously stored products.
- Apply category filters locally.
- Continue exploring the catalog.

### 2. Feature Guarding for Product Creation

Publishing a product requires backend synchronization.

If the user is offline:

- The **Post Product** action is blocked.
- The app informs the user that internet connection is required.

### 3. Checkout Transaction Integrity

In the **Buy Now** flow:

- Users cannot start payment proof upload without internet.
- The UI remains locked during upload to prevent duplicate requests.
- The transaction state remains consistent.

### Design Rationale

Browsing features remain available offline, while critical write operations are protected to avoid corruption, duplicates, or incomplete submissions.

---

## d. Local Storage Strategies

We implemented three distinct local storage strategies aligned with the sprint rubric.

### 1. Relational Database – Room

We use Room to persist every product the user visits.

Stored data enables:

- Offline Catalog fallback
- Recently viewed products
- Offline detail navigation

### 2. Local Files – Draft Persistence

A `DraftManager` stores incomplete product creation forms inside internal storage using a physical file:

```text
product_draft.txt
```text


Saved fields may include:

- Title  
- Description  
- Price  
- Category  

This prevents data loss if the user closes the app unexpectedly.

### 3. SharedPreferences – UI Persistence

We use SharedPreferences to store lightweight preferences.

**Current use case:**

- Remembering the last selected category filter.

This preference remains active even after closing and reopening the app.

---

## e. Multi-threading Strategy

To keep the app fast and smooth, we use **Kotlin Coroutines** to handle heavy tasks in the background without freezing the screen.

- **Coroutines and Dispatchers:** We use `viewModelScope.launch(Dispatchers.IO)` for all heavy tasks in the **Product module**. This includes:

  - **Room & Files:** Saving visited products to the database and writing product drafts to a local file.
  - **Retrofit:** Making API calls to fetch or post products.

  **Result:** By doing this on the IO thread, the user interface remains responsive and never freezes while waiting for data.

- **Advanced Parallel Strategy:** In `ProductViewModel.kt`, we implemented an optimized loading strategy using `async` and `await` inside a `supervisorScope`.

  - **How it works:** When opening the Catalog screen, the app starts two separate background tasks at the same time:
    1. Fetch the Product List  
    2. Fetch the Trending Categories

  - **Benefit:** Instead of waiting for one task to finish before starting the next, both run in parallel. This significantly improves loading speed for the user.

---

## f. Caching Strategies

We implemented caching strategies to improve loading speed, reduce unnecessary backend requests, and provide a smoother user experience.

- **Image Caching – Coil:** We integrated the **Coil** library, which automatically manages:

  - Memory cache  
  - Disk cache  

  **Benefit:** Product images load faster, especially when users revisit products or navigate repeatedly through the Catalog.

- **Manual In-Memory Cache – LRU Cache:** We implemented a custom `ProductCache` using:

```kotlin id="sj8v7z"
android.util.LruCache

 **Design Decision:** Following the 20% memory rule, cache size is dynamically calculated as:
maxMemory / 5

This uses approximately 20% of the available RAM.

- **Use Case:** Frequently requested product statistics or temporary product data can be retrieved instantly from memory without requiring:
New API calls
New Room queries
- **Benefits:**
Faster navigation
Lower backend load
Better responsiveness
Improved perceived performance