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
- The app does not crash
- The user can still see products that were previously opened
- The app shows locally stored data (from `_productStatsBox`) instead of depending only on the backend
- Cached product images display from phone storage (via CachedNetworkImage)

**Technical Implementation:**
- **ConnectivityViewModel** monitors WiFi state via `connectivity_plus` plugin
- **Hive boxes** store product snapshots: `_favoritesBox`, `_productStatsBox`, `_homeBox`
- **Home screen** queries Hive for recently viewed products when offline
- **Catalog screen** queries Hive for cached products and applies local filtering

**Reasoning:** This strategy improves availability because users can continue browsing products they recently interacted with, even if the backend or internet connection is unavailable. Students between buildings with WiFi drops can still see what they were searching for.


#### **2. Local filtering in Catalog when offline**

In the Catalog screen, when there is no internet connection, filters are applied over the products stored locally in Hive.

**Behavior without connection:**
- The user can still filter products locally
- The filter does not call the backend
- Results are limited to cached/recently viewed products stored in `_productStatsBox`
- Filter operations happen in-memory using Dart's Iterable methods

**Technical Implementation:**
- **Local filtering logic** runs on `_productStatsBox.values` instead of making API calls
- **ConnectivityViewModel** detects offline state and switches to local filtering
- **Filter UI remains responsive** - no backend latency

**Reasoning:** This keeps the Catalog screen functional offline while making clear that the app is working with locally available data. Students can refine browsing without WiFi.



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