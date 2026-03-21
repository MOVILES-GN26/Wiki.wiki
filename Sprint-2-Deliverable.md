# Business Questions

## Flutter
| # | Type | Business question | Implemented by | Result/Visualization |
| --- | --- | --- | --- | --- |
| 1 | 2 | Which categories are currently trending based on recent searches? | Sofia Rozo | ejemplo,png |
| 2 | 2 | For a posted product, in the seller view, how many total views has it received? | Sofia Rozo | |



## Kotlin

| # | Type | Business question | Implemented by |
| --- | --- | --- | --- |
| 1 | 2 | For a user who has posted a product, how many days have passed since the last interaction with that product? | Ximena Lopez|
| 2 | 2 | For a posted product, in the seller view, how many total views has it received? | Ximena Lopez|
| 3 | 2 | Which categories are currently trending based on recent searches?  | Ximena Lopez|
| 4 | 2 | How many users have saved one of your posted products as a favorite? | María Juliana Ballesteros | |
| 5 | | | | |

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

### How many users have saved one of your posted products as a favorite?

#### Description

This question helps sellers understand the level of interest and demand for their products

#### Implementation

- Extended the backend with a new GET /products/:id/favorites/count endpoint that counts how many users have saved a specific product as a favorite
- Added favorite toggle functionality in Android, allowing users to save or unsave products directly from the product detail screen
- In the product detail screen, the owner sees how many users have saved their product, while other users see an interactive heart button to add or remove the product from their favorites

---

# All implemented features


---

# Design of the analytics pipeline


---


# Architecture

---

## Design description

---

## Diagrams

---

## Diagrams Rationale


---

## Architectural and design Patterns
| Used in | Pattern name | Description | Implemented by|
| --- | --- | --- | --- |
| Flutter App | | | Nicolás Murillo |
| Kotlin App | | |  |

---


## Tactics

---

# Rationale of architectural design choices

---

# List of Implemented views

| Screenshot | Used In | Implemented by | View name |
| --- | --- | --- | --- |
| <img width="295" height="627" alt="image" src="https://github.com/user-attachments/assets/0972c274-be7d-4a15-82fc-21eefea36748" />| Kotlin App | Ximena Lopez | Onboarding welcome |
|<img width="287" height="621" alt="image" src="https://github.com/user-attachments/assets/22ace6f4-7d15-4c32-b1d0-2339df02d9c8" /> | Kotlin App | Ximena Lopez | Onboarding save |
| <img width="289" height="616" alt="image" src="https://github.com/user-attachments/assets/06bf746d-78a4-4520-81f3-51041660f6de" /> | Kotlin App | Ximena Lopez | Onboarding start |
| <img width="267" height="604" alt="image" src="https://github.com/user-attachments/assets/524159de-e1fd-45e7-a018-b946eff2e23a" /> | Kotlin App | Ximena Lopez | Catalog of products |
| <img width="271" height="608" alt="image" src="https://github.com/user-attachments/assets/f9944ad3-6fb5-4d16-a0f3-e88837634f03" /> | Kotlin App | Ximena Lopez | All filters |
| <img width="273" height="610" alt="image" src="https://github.com/user-attachments/assets/7046da54-c119-4ebd-945d-53cb33d29153" />| Kotlin App | Ximena Lopez | Sort filter |
| <img width="272" height="604" alt="image" src="https://github.com/user-attachments/assets/7c554bda-6524-4411-9be2-3c8f7c809d60" />| Kotlin App | Ximena Lopez | Condition filter |
| <img width="273" height="607" alt="image" src="https://github.com/user-attachments/assets/27b2cf0c-060a-4aa5-99d1-3185c4293d48" /> | Kotlin App | Ximena Lopez | Post a product |
| <img width="271" height="609" alt="image" src="https://github.com/user-attachments/assets/6aa663dc-6aaa-409c-a23c-ae689969eb48" /> | Kotlin App | Ximena Lopez | Product detail |


---

# Special features

## Flutter
| Feature requirement | Feature description | Implemented by | Screenshots |
| --- | --- | --- | --- |
|use of at least one sensor in the phone | | Nicolás Murillo And Sofía Rozo | |
|answer type 2 questions| | Nicolás Murillo And Sofía Rozo | |
|are context aware| | Nicolás Murillo And Sofía Rozo | |
|are considered smart features | | Nicolás Murillo And Sofía Rozo | |
|allow users authentication | | Nicolás Murillo And Sofía Rozo | |
|use external services | | Nicolás Murillo And Sofía Rozo | |

## Kotlin

| Feature Requirement | Description | Implemented by | 
|--------------------|------------|----------------|
| Use of phone sensor | Uses the device camera to capture images for product image to crate | Ximena Lopez |
| Answer Type 2 Questions | Which categories are currently trending based on recent searches? | Ximena Lopez |
| Context aware | | - |
| Smart features |  | - |
| User authentication | Allows users to log in and manage their accounts securely | - |
| External services | Integrates backend APIs and third-party services | - |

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


### Answer Type 2 Questions – Trending Categories
#### Business Question
Which categories are currently trending based on recent searches?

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



# Ethics Video

