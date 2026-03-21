# 1. Business Questions

## Flutter
| # | Type | Business question | Implemented by | Rationale |
| --- | --- | --- | --- | --- |
| 1 | 2 | Which categories are currently trending based on recent searches? | Sofia Rozo | Knowing which categories buyers search most frequently allows sellers to prioritize what they list and helps the platform surface relevant content, increasing the likelihood of a successful transaction. |
| 2 | 2 | For a posted product, in the seller view, how many total views has it received? | Sofia Rozo | View count gives sellers a direct signal of their listing's visibility. If a product has many views but no buyers, the seller can adjust the price or description; if it has few views, they know discoverability is the problem. |
| 3 | 2 | How many users have saved one of your posted products as a favorite? | Nicolás Murillo | Knowing how many users have saved yur products in favorites gives the user an  idea of how likely is that he or she can sell the product in the future, or how good option is her or his product, providing a better experience by reducing the user uncertainity | 


### * Which categories are currently trending based on recent searches?

#### Description
This functionality allows users to identify the most popular categories based on recent search activity within the app. The system tracks user searches by category in the backend. 

#### Implementation
- Each time a user performs a search filtered by category, an event is stored in the backend.
- The system aggregates the number of searches per category.
- Categories are ranked based on search frequency.

#### User Experience

This information is presented in two ways:

1. **Main Screen**  
   Displays the top 5 most searched categories in the Trending categories.

2. **Catalog Screen**  
   Categories are ordered dynamically from most used to least used, improving filtering usability.

#### Screenshots
| Main View | Catalog View |
|-----------|-------------|
| <img width="274" height="607" alt="image" src="https://github.com/user-attachments/assets/e19b13f5-8eb8-4ffe-b47e-4acb17af8050" /> | <img width="274" height="607" alt="image" src="https://github.com/user-attachments/assets/245d4a0d-3335-4bbf-b88d-4986784fbffb" /> |


### * For a posted product, in the seller view, how many total views has it received?

#### Description

Every time any user opens a product detail screen, that event is recorded as a row in the interactions table. When the opener is the seller (owner), instead of recording a new view, the app fetches the aggregated view count and displays it as a badge overlaid on the product image.

#### Implementation

- Each view is stored as a row in the interactions table, capturing the product ID, the viewer's user ID (nullable for anonymous users), the seller ID, and a timestamp.
- When a non-owner opens a product, the client fires a POST /interactions/view request. The call is fire-and-forget — errors are silently ignored so a failed save never blocks the UI. JWT is optional, allowing anonymous views to be recorded.
- The backend exposes GET /interactions/product/:id/stats, which runs a COUNT(*) over all rows for that product and returns the total view count, the last viewed timestamp, and the last viewer's ID. This endpoint is exempt from rate limiting.
- When the product detail screen opens, the app decodes the locally stored JWT to extract the current user's ID. It then compares that ID against the product's sellerId.
- If the user is not the owner, a view is registered. If the user is the owner, the stats endpoint is called instead and the count is stored in local state.
#### User experience:

- View count badge: Only visible to the owner. Rendered as a semi-transparent pill overlaid on the top-right corner of the hero image, showing an eye icon and the total view count. Completely hidden for non-owners.

| Main View |
|-----------|
| <img width="274" height="607" alt="image" src="https://github.com/user-attachments/assets/3a200bea-a2da-4a97-b2c6-3183461353d4" />|


### * For a posted product, in the seller view, how many users have saved it as a favorite? *
Description

Every time any user marks a product as a favorite, that event is recorded. When the viewer is the seller (owner), instead of triggering a new favorite action, the app fetches the aggregated favorite count and displays it as a badge overlaid on the product image.

#### Implementation
Each favorite is stored in the users favorites list.
When a non-owner taps the "favorite" action, the client fires a POST request. This call persists the favorite relationship and can also toggle (add/remove) depending on whether the product was already favorited. JWT is required to associate the action with a user.
The backend exposes GET /favorites/product/:id/stats, which runs a COUNT(DISTINCT user_id) over all rows for that product and returns the total number of unique users who have favorited it, along with optional metadata such as the last favorited timestamp.
When the product detail screen opens, the app decodes the locally stored JWT to extract the current user's ID and compares it against the product's sellerId.
If the user is not the owner, they can add/remove the product from favorites. If the user is the owner, the stats endpoint is called and the count is stored in local state.

#### User experience:
Favorite count badge: Only visible to the owner. Rendered as a semi-transparent pill overlaid on the top-right corner of the hero image, showing a heart icon and the total number of users who have favorited the product. Completely hidden for non-owners.
| Main View |
|-----------|
| <img width="451" height="514" alt="image" src="https://github.com/user-attachments/assets/28a6d92c-e201-40a7-bf76-0d4863cc9e72" /> |


## Kotlin

| # | Type | Business question | Implemented by | Rationale |
| --- | --- | --- | --- | --- |
| 1 | 2 | For a user who has posted a product, how many minutes have passed since the last interaction with that product? | Santiago Pineda | This metric allows sellers to understand how recently users have interacted with their products. A recent interaction indicates active interest, while longer inactivity may suggest the need to update or promote the listing. |
| 2 | 2 | For a posted product, in the seller view, how many total views has it received? | Ximena Lopez| This metric helps sellers evaluate the visibility and reach of their products. A higher number of views indicates greater exposure, allowing sellers to assess product attractiveness and adjust pricing or descriptions accordingly. |
| 3 | 2 | Which categories are currently trending based on recent searches?  | Ximena Lopez| This insight allows users to identify which categories are currently popular based on recent search activity. It improves product discovery and helps both buyers and sellers focus on high-demand categories. |
| 4 | 2 | How many users have saved one of your posted products as a favorite? | María Juliana Ballesteros | By showing this count to sellers directly on the product detail screen, they can identify which listings generate the most engagement and make informed decisions about pricing or promotion. |


### * For a user who has posted a product, how many days have passed since the last interaction (view or message) with that product?

#### Description
This question allows sellers to understand how recently users have interacted with their products.

#### Implementation

- Every time a user opens the detail view of a product, the mobile app sends a request to the backend through the POST /interactions/view endpoint.
- This endpoint records the interaction associated with the product, and when available, also stores the user who generated it and the seller related to that product.
- Each interaction is stored with its corresponding timestamp, allowing the system to keep a history of product activity.
- To answer this business question, the backend identifies the most recent interaction registered for the product.
- Then, the system calculates the difference between the current time and the timestamp of that latest interaction.
- The result is returned as relative elapsed time and displayed in the seller interface (for example, 31m ago or 2 days ago).

#### Evidence 

| Seller profile | Seller profile |
| ---- | ---- |
| <img width="550" height="587" alt="image" src="https://github.com/user-attachments/assets/f44488b0-93f8-41bc-95cc-339db39df5da "/> | <img width="272" height="608" alt="image" src="https://github.com/user-attachments/assets/98e95c98-1af9-4e3a-b3a3-9f94779b69ee" /> |

### * For a posted product, in the seller view, how many total views has it received?

#### Description

This question helps sellers measure the visibility and engagement of their products.

#### Implementation

- Every time a user accesses a product detail page, the application calls the POST /interactions/view endpoint.
- This request registers a new view interaction for that product in the backend.
- The system stores each view as an interaction event, which allows the backend to accumulate the total number of times the product has been opened.
- To answer this business question, the backend exposes the GET /interactions/product/:id/stats endpoint.
- This endpoint retrieves the aggregated statistics of the product, including the total number of recorded views.
- The resulting value is then shown in the seller interface so the product owner can monitor the visibility of their listing.


#### Evidence


| Producto detail | Seller profile |
|-----------|-------------|
|<img width="274" height="607" alt="image" src="https://github.com/user-attachments/assets/0cce128f-fcf8-410b-b90a-cd0f64476c13" /> | <img width="274" height="274" alt="image" src="https://github.com/user-attachments/assets/f44488b0-93f8-41bc-95cc-339db39df5da "/> |

### * How many users have saved one of your posted products as a favorite?

#### Description

This question helps sellers understand the level of interest and demand for their products

#### Implementation

- Extended the backend with a new GET /products/:id/favorites/count endpoint that counts how many users have saved a specific product as a favorite
- Added favorite toggle functionality in Android, allowing users to save or unsave products directly from the product detail screen
- In the product detail screen, the owner sees how many users have saved their product, while other users see an interactive heart button to add or remove the product from their favorites


### * Which categories are currently trending based on recent searches?

#### Description
This functionality allows users to identify the most popular categories based on recent search activity within the app.

The system tracks user searches by category in the backend. These search events are stored and aggregated to determine which categories are currently trending.

#### Implementation
- Each time a user performs a search filtered by category, an event is stored in the backend.
- The system aggregates the number of searches per category.
- Categories are ranked based on search frequency.

#### User Experience

This information is presented in two ways:

1. **Main Screen**  
   Displays the top 5 most searched categories in the Trending categories.

2. **Catalog Screen**  
   Categories are ordered dynamically from most used to least used, improving filtering usability.

####  Screenshots

| Main View | Catalog View |
|-----------|-------------|
| <img width="325" height="727" alt="image" src="https://github.com/user-attachments/assets/87ed66ea-d621-4635-9373-73b6b4bbb50d" /> |<img width="336" height="740" alt="image" src="https://github.com/user-attachments/assets/c999ecc9-06da-4e13-99a3-46ea981f78a4" /> |


---

# 2. All implemented features

## Flutter 


### Authentication
- Onboarding: 3-slide intro with page indicators and navigation
- Registration: university email validation (@uniandes.edu.co), major autocomplete, password strength validation
- Login: JWT-based session with access/refresh tokens, password visibility toggle
- Auth Gate: determines initial screen on startup, validates token, auto-refreshes when expired, handles logout

### Home
- Hero banner with gradient overlay
- Trending categories fetched from API with Material icons
- Recent listings carousel: horizontal scroll, cached images, tap to detail

### Catalog
- Product grid: 2-column layout, pull-to-refresh, loading/error states
- Search bar: text input for product search
- Filters: category chips, price sort (low/high), condition filter, multi-filter bottom sheet with clear all
- Category strip: horizontal scrollable icons with selection highlight
- Location-based "Near you" section: shows products near user's current campus building via GPS

### Product Detail
- Full product info: hero image, title, price, condition, description, location
- Seller info: name, major, avatar
- View count badge: visible only to the product owner
- Automatic view registration: registered only when a non-owner opens the product

### Post an Item
- Photo capture: camera or gallery, preview, remove
- Form: title, description, category autocomplete, condition chips, building location autocomplete, price
- Post as: choose between Personal Profile or a Store
- Full validation: all fields required, character limits enforced
- Auto-navigate to Home on successful submission

### Profile
- Profile display: avatar, name, major, email
- My listings grid: 2-column, tap to detail
- Edit profile: name, major, avatar upload from gallery, optional password change
- Delete listing: confirmation dialog, auto-removes from list
- Logout

### Navigation
- Bottom nav bar: 5 tabs (Home, Catalog, Post, Favorites, Profile)
- Post tab opens as full-screen modal dialog
- IndexedStack preserves state across tab switches

### Core Services
- API Service: auth, products, profile, image upload, trending, stats endpoints
- Storage Service: secure token persistence
- Location Service: GPS permission handling, campus boundary check, nearest building + nearby buildings calculation
- Image Picker: camera/gallery with compression

### Design
- Context-aware theme: light mode 6 AM–6 PM, dark mode 6 PM–6 AM
- Custom color scheme: gold/olive accents, Plus Jakarta Sans font, Material 3
- Consistent feedback: loading spinners, inline validation errors, snackbars, pull-to-refresh

### 6. Technical / Architectural Features
- RESTful API integration (NestJS backend)
- MVVM architecture

## Kotlin 
 
Below is the list of all implemented features in AndesHub, grouped by functionality domain.

### 1. User Authentication & Security
- User authentication and authorization via REST API
- Secure session management using EncryptedSharedPreferences
- Automatic authorization interceptor (Bearer token injection)
- User profile retrieval and display


### 2. Product Discovery & Management
- Dynamic product catalog with pagination
- Advanced filtering (category, condition, keyword search)
- Sorting products by price (ascending/descending)
- Product detail view with descriptions and location
- Remote image loading and caching using Coil


### 3. Seller Tools & Inventory
- Product creation flow (title, description, price)
- Image upload from camera and gallery
- Seller dashboard for product monitoring
- Store creation and management


### 4. Engagement & Social Features
- Favorites system (save products)
- Favorites counter per product
- Interaction tracking (views analytics excluding owner)
- External contact via WhatsApp


### 5. Advanced UI/UX Features
- Context-aware dynamic theming (light/dark mode)
- State-driven UI using LCE pattern
- Reactive UI updates with Kotlin Flows
- Material Design 3 implementation


### 6. Technical / Architectural Features
- RESTful API integration (NestJS backend)
- MVVM architecture with UDF
- Asynchronous processing using Kotlin Coroutines

---

# Design of the analytics pipeline

<img width="1306" height="588" alt="image" src="https://github.com/user-attachments/assets/b2d04ad2-7f2a-471b-9a4c-d6ee75e203ac" />


# Design of the analytics pipeline

<img width="1306" height="588" alt="image" src="https://github.com/user-attachments/assets/b2d04ad2-7f2a-471b-9a4c-d6ee75e203ac" />


* **Node 1: Data Source (Interaction)**
    * **User Events:** Users interact with the **Flutter** or **Kotlin** apps.
    * **Actions:** They trigger "Product Views" (opening a detail page) or "Category Searches" (filtering the catalog).
* **Node 2: Frontend (Flutter & Kotlin)**
    * **Dual-Framework:** Developing in both Flutter (cross-platform) and Kotlin (native Android).
    * **Mechanism:** Sends REST HTTP POST calls to the NestJS API. If the call fails, it doesn't block the UI (silent errors).
* **Node 3: Storage (PostgreSQL)**
    * **Raw Tables:** Data is stored in two tables:
        * `interactions`: Stores `product_id`, `user_id`, `seller_id`, and `viewed_at`.
        * `category_searches`: Stores the `category` string and `searched_at`.
* **Node 4: Processing (NestJS + TypeORM)**
    * **On-Demand Queries:** Uses `TypeORM QueryBuilder` to calculate metrics only when requested.
    * **Logic:** * **InteractionsService:** Runs `COUNT()` and `MAX(viewed_at)` for specific products.
        * **TrendingService:** Runs `COUNT()` grouped by category, filtered by the last 7 days, and limited to the top 5.
* **Node 5: Analyze (JSON Output)**
    * **Data Formatting:** The backend transforms SQL results into clean JSON objects like:
        * `{ views: 42, last_viewed: "2026-03-20..." }`
        * `[{ category: "Electronics", count: 15 }, ...]`
* **Node 6: Presentation (UI Consumption)**
    * **Visuals:** Data is rendered as **badges** (eye icon for views, heart for favorites) or **trending chips**.
    * **Logic:** Only the **seller** sees the analytics badges; buyers see a standard interface.


---


# Architecture

---

## Flutter

## Architecture Diagram 
![Untitled (2)](https://github.com/user-attachments/assets/1939b6bb-4500-4815-b0fd-fa00b332daec)
 
### Rationale:

We chose this approach because MVVM makes it much easier to react quickly to changes. The ViewModel sits in the middle, so when something changes in the data or logic, the UI updates cleanly without needing to touch a bunch of unrelated code.

On top of that, organizing everything into layers (View, ViewModel, backend, database) keeps responsibilities clear and avoids tight coupling. Each part does its own job, which makes the app easier to maintain, test, and scale over time.

Including the backend and database in the diagram just gives the full picture of how data actually flows through the system, not just what happens on the mobile side. Overall, it’s a setup that helps us move faster without things getting messy.

### Design Patterns

#### DTO (Data Transfer Object)

Listing, AuthUser, and OrderModel basically act as DTOs. They just move data between layers and expose fromJson / toJson. No business logic inside, just plain data holders.

#### Provider as a lightweight DI / Service Locator

In main.dart, MultiProvider registers all the ViewModels and injects them into the widget tree. It’s essentially acting as a simple IoC container without too much complexity.

#### State Machine with Enum

Each ViewModel uses enums to represent its state. It’s a simple but explicit way to manage UI states (loading, success, error, etc.) without things getting messy.

#### Facade

ApiService works as a facade over HTTP:

Hides headers, timeouts, token injection, multipart, error handling, etc.
From the outside, you just call something like createOrder(productId, quantity) without worrying about HTTP details
Observer

ChangeNotifier is basically the Observer pattern in action:

notifyListeners() updates all subscribed Consumers
Also used explicitly with addListener / removeListener (e.g., in login_view.dart and register_view.dart) to react to auth state changes

#### Repository / Service Layer
ApiService centralizes all HTTP calls. Single source of truth for backend communication
StorageService handles secure local storage
ViewModels never call http.get directly, everything goes through these services

#### Singleton (soft)
ApiConfig uses only static members. Behaves like a static Singleton
StorageService._storage is static const, so the same FlutterSecureStorage instance is shared everywhere

#### Factory Method

Each model has a fromJson(...) factory constructor:

Encapsulates how JSON is mapped into domain objects
Keeps object creation clean and consistent
## Kotlin 

### Diagram

![DiagramKotlin](https://github.com/user-attachments/assets/8d497e62-498f-4334-a81f-16a4d3a4731b)

### Components diagram

![diagramacomp](https://github.com/user-attachments/assets/b000a7c0-29f5-491d-b2e9-4dbf6291903f)




### MVVM Architecture 
AndesHub follows the MVVM (Model-View-ViewModel) architectural pattern, organized in four layers that communicate in a single direction: data flows downward and user events travel upward. This unidirectional flow makes the app predictable and easier to debug, since each layer has a single responsibility.

**UI layer** contains all the Compose screens, reusable components like ProductCard and SearchBar, and the navigation system. This layer only does two things: display what the ViewModel tells it to display, and forward user actions (like tapping a button) back up to the ViewModel. It never talks directly to the backend.

**ViewModel layer** is the brain of the app. It holds the UI state as StateFlow, so screens automatically update when data changes (Observer pattern). It also contains the business logic — for example, the MajorCategoryMapper smart feature lives here, reordering catalog products based on the user's major without any intervention from the UI or the backend.

**Repository layer** acts as the intermediary between the ViewModels and the backend. ViewModels never know whether data comes from the network or local storage — they just ask the repository and get a result back. This means if the backend API changes, only the repository needs to be updated.

**Data layer** handles all the low-level details: RetrofitClient sends HTTP requests to the NestJS backend with a JWT interceptor that automatically attaches the auth token to every request, SessionManager persists the user's token and profile data securely using EncryptedSharedPreferences, and the domain models (Product, Store, UserProfile) define the data structures used across the entire app.

## Architectural and design Patterns

- **MVVM (Model-View-ViewModel)** is the core architectural pattern of the app. It separates the UI from the business logic, making each layer independently testable and maintainable. Jetpack Compose integrates natively with this pattern through `StateFlow` and `collectAsState()`.
- **Observer pattern** connects the UI layer with the ViewModel layer. Each screen observes a `StateFlow` exposed by its ViewModel — when the state changes, the UI recomposes automatically without any manual refresh calls. This is implemented via Kotlin's `collectAsState()` and `collectAsStateWithLifecycle()`, which ensure the UI only updates when the screen is visible, avoiding unnecessary recompositions.
- **Repository pattern** decouples the ViewModels from the data sources. Each ViewModel delegates data access to a repository, which means switching from REST to GraphQL or adding local caching with Room would only require changes in the repository — not in the ViewModel or the UI.
- **Factory pattern** is used to instantiate ViewModels that require constructor parameters like `Context`. A `ViewModelProvider.Factory` is passed when creating the ViewModel so Android's lifecycle system can manage it correctly.
- **Singleton pattern** is applied to `RetrofitClient` and `SessionManager`. Both are declared as Kotlin `object`, ensuring a single instance exists throughout the app's lifetime. This guarantees that the JWT token is always read from the same source and that HTTP clients are not recreated on every request.
- **Unidirectional data flow** is enforced as an architectural tactic across all layers. Data only moves downward (from backend to UI) and user events only move upward (from UI to backend). No layer skips another — the UI never calls the API directly, and the repository never touches the UI.
- **State pattern** is used within each screen to manage UI states explicitly. Every ViewModel exposes a sealed class with states like `Loading`, `Success`, and `Error`, so the UI always knows exactly what to render and there are no ambiguous intermediate states.


---

# Special features

## Flutter
| Feature requirement | Feature description | Implemented by |
| --- | --- | --- | 
|use of at least one sensor in the phone | Uses the device camera to capture product images when creating a listing,and also uses camera when updating the profile picture. It also uses the GPS sensor to detect the user's current location on campus and surface nearby products in the catalog | Sofía Rozo and Nicolás Murillo | 
|answer type 2 questions| Which categories are currently trending based on recent searches?, shown on the Home screen. (2) For a posted product, how many total views has it received?, shown exclusively to the seller on the product detail screen (3) For a posted product, in the seller view, how many users have saved it as a favorite?, it reduces the uncertainity of the user, improving UX| Sofía Rozo and Nicolás Murillo | 
|are context aware| The app applies a time-based dynamic theme: light mode from 6 AM to 6 PM, and dark mode from 6 PM to 6 AM, adapting the UI automatically to ambient lighting conditions without any user intervention | Sofía Rozo | 
|are considered smart features | Location-aware catalog that detects the user's position via GPS and highlights products available near their current campus building| Sofía Rozo | 
|allow users authentication | Full authentication flow: registration with university email validation, login with JWT access and refresh tokens, and persistent session management using secure local storage | Nicolás Murillo And Sofía Rozo | 
|use external services | MinIO (S3-compatible) for product image storage and retrieval; WhatsApp deep-link integration to contact sellers directly| Nicolás Murillo And Sofía Rozo | 

## Kotlin

| Feature Requirement | Description | Implemented by | 
|--------------------|------------|----------------|
| Use of phone sensor | Uses the device camera to capture images for product image to crate | Ximena Lopez |
| Use of phone sensor | Uses the NFC sensor to authenticate users by tapping a physical card | Santiago Pineda |
| Answer Type 2 Questions | Which categories are currently trending based on recent searches? | Ximena Lopez |
| Context aware | The app detects the current time of day using the device's system clock and automatically switches to dark mode between 7:00 PM and 6:00 AM, without any user intervention. | María Juliana Ballesteros |
| Smart features | When a user opens the Catalog screen without any active filters, the product list is automatically reordered to show products from categories relevant to their major first. | María Juliana Ballesteros |
| Smart features | Dynamically reorganizes catalog categories based on recent user search activity, prioritizing the most frequently searched categories. This allows the system to adapt to user behavior and highlight the most relevant content, improving product discovery and user experience. | Ximena Lopez |
| User authentication | Allows users to log in and manage their accounts securely | Santiago Pineda |
| External services | Integrates backend APIs and third-party services | María Juliana Ballesteros, Ximena Lopez, Santiago Pineda  |
| External services (WhatsApp Integration) | Allows users to contact sellers through WhatsApp by redirecting them to the app via a button in the interface | Ximena Lopez |

### Use of Phone Sensor – Camera

#### Description
This functionality allows sellers to capture images of their products directly using the device camera when creating a new listing.

#### Implementation
- The application uses the device camera sensor to capture images.
- When the user selects the option to upload a product image, the camera is triggered.
- The captured image is processed and uploaded to the backend as part of the product creation flow.
- The image is then stored and associated with the product in the database.

#### User Experience
1. The user selects the option to create a new product.
2. The user chooses to upload an image or take a photo.
3. The camera opens automatically.
4. The user takes a photo of the product.
5. The image is previewed and then uploaded.

#### Demo Video
https://github.com/user-attachments/assets/53d669b7-4870-453f-973d-3732687b4342

#### Value
This feature simplifies the product listing process by allowing users to quickly capture and upload images without leaving the app, improving usability and efficiency.


## NFC Login – Use of Phone Sensor

**Description**

Users can log in by tapping a physical NFC card against their device, simulating the experience of using a student ID card to access the platform.
Implementation

The app uses the device's NFC sensor to read a physical card that contains the user's credentials. When the card is detected while the login screen is open, the app reads the information and triggers the login automatically, without the user having to type anything. On the backend, a dedicated endpoint handles this type of authentication separately from the standard login flow.

**User Experience**

The user opens the app and stays on the login screen.
They tap their NFC card against the device.
The app reads the card and logs in automatically.
The user is redirected to the home screen without typing anything.


## User Authentication

**Description**

This functionality allows users to securely register, log in, and manage their accounts within the app. Authentication is handled via JWT (JSON Web Tokens) and supports both standard credentials systems login and NFC-based login using a physical card.

**Implementation**

- Register: Users provide their full name, university email (@uniandes.edu.co), major, phone number, and password. The backend validates the data, hashes the password using bcrypt, and returns a JWT access token and refresh token.

- Login: Users authenticate with their email and password. The backend verifies the credentials and returns tokens, which are stored securely using EncryptedSharedPreferences.

- Token Injection: The RetrofitClient uses an OkHttp interceptor to automatically attach the Authorization: Bearer <token> header to every authenticated request.

**Security Considerations**

Passwords are hashed with bcrypt on the backend.
Tokens are stored in EncryptedSharedPreferences using AES256 encryption.
All authenticated endpoints are protected with JwtAuthGuard on the backend.

# Connection with Backend Services

**Description**

The app connects to a NestJS backend through a REST API. Retrofit handles all HTTP communication, with a single centralized client that manages the base URL and automatically attaches the auth token to every request.

**Implementation**

Retrofit + OkHttp: RetrofitClient is a singleton that sets up Retrofit with Gson for JSON parsing. An OkHttp interceptor reads the stored JWT and adds the Authorization header on every outgoing request, so individual calls don't need to worry about authentication.
Service Interfaces: API endpoints are declared in ApiService and AuthService using Retrofit annotations. This keeps the endpoint definitions clean and separate from the business logic.

Each feature has its own repository that calls the API and wraps the result in Result<T>. HTTP errors from the backend (like 401 or 409) are caught as HttpException and the error message is extracted from the response body to show to the user. Generic network failures fall back to a connection error message.

Endpoints: The backend exposes resources for authentication, product management, user profiles, stores, and interaction tracking. Each group follows standard REST conventions, using GET, POST, PATCH, and DELETE depending on the operation.


# Ethics Video

https://youtu.be/9sgqnAJBj0c?si=Zee1RquDN5_yKoTf
