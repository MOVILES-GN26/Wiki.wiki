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
