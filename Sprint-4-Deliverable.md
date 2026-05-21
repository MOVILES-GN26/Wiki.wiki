[Ethics Video]()

## 1. Value Proposition

### 1.1 App Value Proposition

Describe the value proposition of the app based on:

- Implemented features
- Implemented Business Questions
- Proposed revenue model
- Collected data

### 1.2 Justification

Explain why the app provides value to its users and how the implemented features and data support that value proposition.

---

## 2. Implemented Features

> The Wiki must list all functionalities delivered in the sprint and differentiate which ones belong to Sprint 2, Sprint 3, and Sprint 4.

### 2.1 Sprint 2 Features

| Feature | Description | Platform | Responsible member | Evidence |
|---|---|---|---|---|
| `<feature name>` | `<description>` | Flutter / Kotlin / Both | `<name>` | `<screenshots / link>` |

### 2.2 Sprint 3 Features

| Feature | Description | Platform | Responsible member | Evidence |
|---|---|---|---|---|
| `<feature name>` | `<description>` | Flutter / Kotlin / Both | `<name>` | `<screenshots / link>` |

### 2.3 Sprint 4 New Features

| Feature | Description | Platform | Responsible member | Sprint 4 requirement covered | Evidence |
|---|---|---|---|---|---|
| `<feature name>` | `<description>` | Flutter / Kotlin / Both | `<name>` | Concurrency / Local storage / Caching / Eventual connectivity | `<screenshots / link>` |

---

## 3. Sprint 4 Features by Platform

### 3.1 Flutter Subgroup

| Feature | Description | Responsible member | Requirement covered | Evidence |
|---|---|---|---|---|
| `<feature name>` | `<description>` | `<name>` | `<requirement>` | `<evidence>` |

### 3.2 Kotlin Subgroup

| Feature | Description | Responsible member | Requirement covered | Evidence |
|---|---|---|---|---|
| `<feature name>` | `<description>` | `<name>` | `<requirement>` | `<evidence>` |

---

## 4. New Views Implemented

> The sprint requires X new views in total, where X is the number of team members. The total is counted across both platforms: platform A + platform B = X.

### 4.1 Flutter Views

| View | Description | Related feature | Responsible member | Evidence |
|---|---|---|---|---|
| `<view name>` | `<description>` | `<feature>` | `<name>` | `<screenshot>` |

### 4.2 Kotlin Views

| View | Description | Related feature | Responsible member | Evidence |
|---|---|---|---|---|
| `<view name>` | `<description>` | `<feature>` | `<name>` | `<screenshot>` |

---

## 5. Business Questions

> The Wiki must specify the Business Questions for this sprint and differentiate Sprint 2, Sprint 3, and Sprint 4 BQs. Sprint 4 BQs must be different from the previous ones.

### 5.1 Sprint 2 Business Questions

#### Flutter
| # | Type | Business question | Implemented by | Rationale |
| --- | --- | --- | --- | --- |
| 1 | 2 | Which categories are currently trending based on recent searches? | Sofia Rozo | Knowing which categories buyers search most frequently allows sellers to prioritize what they list and helps the platform surface relevant content, increasing the likelihood of a successful transaction. |
| 2 | 2 | For a posted product, in the seller view, how many total views has it received? | Sofia Rozo | View count gives sellers a direct signal of their listing's visibility. If a product has many views but no buyers, the seller can adjust the price or description; if it has few views, they know discoverability is the problem. |
| 3 | 2 | How many users have saved one of your posted products as a favorite? | Nicolás Murillo | Knowing how many users have saved yur products in favorites gives the user an  idea of how likely is that he or she can sell the product in the future, or how good option is her or his product, providing a better experience by reducing the user uncertainity | 

#### Kotlin
| # | Type | Business question | Implemented by | Rationale |
| --- | --- | --- | --- | --- |
| 1 | 2 | For a user who has posted a product, how many minutes have passed since the last interaction with that product? | Santiago Pineda | This metric allows sellers to understand how recently users have interacted with their products. A recent interaction indicates active interest, while longer inactivity may suggest the need to update or promote the listing. |
| 2 | 2 | For a posted product, in the seller view, how many total views has it received? | Ximena Lopez| This metric helps sellers evaluate the visibility and reach of their products. A higher number of views indicates greater exposure, allowing sellers to assess product attractiveness and adjust pricing or descriptions accordingly. |
| 3 | 2 | Which categories are currently trending based on recent searches?  | Ximena Lopez| This insight allows users to identify which categories are currently popular based on recent search activity. It improves product discovery and helps both buyers and sellers focus on high-demand categories. |
| 4 | 2 | How many users have saved one of your posted products as a favorite? | María Juliana Ballesteros | By showing this count to sellers directly on the product detail screen, they can identify which listings generate the most engagement and make informed decisions about pricing or promotion. |


### 5.2 Sprint 3 Business Questions

#### Flutter
| # | Type | Business question | Implemented by | Rationale |
| --- | --- | --- | --- | --- |
| 1 | 3  | What percentage of completed transactions select on-campus pickup versus home delivery?| Sofia Rozo  |To analyze the preferred delivery methods of the university community, allowing the app to optimize 'on-campus' meeting point suggestions and determine if the platform is primarily serving local campus needs or broader commercial transactions.  |
| 2 | * (1&4) | How do the amounts of each purchase behave according to the categories? | Nicolás Murillo | Combine Type 1 to track telemetry data on money spent in the app and Type 4 to benefit from data that discriminates and compares earnings in different categories to properly focus future efforts | 

#### Kotlin
| # | Type | Business question | Implemented by | Rationale |
| --- | --- | --- | --- | --- |
| 1| 3 | What percentage of product visits come from Home vs Catalog vs Favorites? |  Ximena Lopez  | To understand which section of the app most effectively drives product discovery and user engagement. By comparing visits coming from Home, Catalog, and Favorites, the team can optimize navigation design, prioritize high-performing entry points, and improve the overall marketplace experience for university students. |
| 2 | 3 | What percentage of purchases come from products that were previously saved as favorites? | María Juliana Ballesteros | To analyze whether the favorites feature effectively drives purchasing decisions among university students, allowing the app to optimize the discovery experience and determine if saving a product to favorites is a meaningful step in the buying journey or simply a passive browsing behavior. |
| 3 | 3 | What is the ratio of NFC logins versus standard email/password logins? | Santiago Pineda | To understand how students prefer to authenticate in the app, allowing the team to evaluate the adoption of the NFC feature and determine whether investing further in hardware based authentication is worthwhile. |

### 5.3 Sprint 4 Business Questions

#### Flutter
| # | Type | Business question | Implemented by | Rationale |
| --- | --- | --- | --- | --- |
| 1 | 2  | How many of the seller’s published products have received at least one interaction in the last 24 hours? | Sofia Rozo  |This question helps sellers quickly identify whether their published products are currently receiving attention. By showing the number of active listings with recent interactions, the app gives sellers a direct and actionable insight to decide whether they should update, promote, or adjust inactive products. |
|  |  |  | Nicolás Murillo |  | 

---

## 6. Eventual Connectivity Strategy

> Every functionality in the apps must have its corresponding eventual connectivity strategy implemented.

### 6.1 General Strategy

Describe the general eventual connectivity strategy used by the team.

### 6.2 Flutter Eventual Connectivity Strategy

| Functionality | Online behavior | Offline behavior | Synchronization behavior | Evidence |
|---|---|---|---|---|
| `<functionality>` | `<description>` | `<description>` | `<description>` | `<evidence>` |

### 6.3 Kotlin Eventual Connectivity Strategy

| Functionality | Online behavior | Offline behavior | Synchronization behavior | Evidence |
|---|---|---|---|---|
| `<functionality>` | `<description>` | `<description>` | `<description>` | `<evidence>` |

---

## 7. Local Storage Strategy

> At least one new feature must implement a local storage strategy per mobile app.

### 7.1 General Local Storage Strategy

Describe what data is stored locally and why.

### 7.2 Flutter Local Storage Strategy

| Feature | Data stored locally | Purpose | Technology used | Evidence |
|---|---|---|---|---|
| `<feature>` | `<data>` | `<purpose>` | `<technology>` | `<evidence>` |

### 7.3 Kotlin Local Storage Strategy

| Feature | Data stored locally | Purpose | Technology used | Evidence |
|---|---|---|---|---|
| `<feature>` | `<data>` | `<purpose>` | `<technology>` | `<evidence>` |

---

## 8. Multi-threading / Concurrency Strategy

> At least one new feature must implement a multi-threading or concurrency strategy per mobile app, and this functionality has to exist in both platforms.

### 8.1 General Concurrency Strategy

Describe the general strategy used for concurrency, multi-threading, or asynchronous processing.

### 8.2 Flutter Concurrency Strategy

| Feature | Concurrency strategy | Reason for using it | Evidence |
|---|---|---|---|
| `<feature>` | `<strategy>` | `<justification>` | `<code / screenshot>` |

### 8.3 Kotlin Concurrency Strategy

| Feature | Concurrency strategy | Reason for using it | Evidence |
|---|---|---|---|
| `<feature>` | `<strategy>` | `<justification>` | `<code / screenshot>` |

---

## 9. Caching Strategy

> At least one new feature must implement a caching strategy per mobile app. In groups of 5, this new feature may be implemented only in one platform.

### 9.1 General Caching Strategy

Describe what data is cached and why.

### 9.2 Flutter Caching Strategy

| Feature | Cached data | Cache usage | Cache invalidation/update strategy | Evidence |
|---|---|---|---|---|
| `<feature>` | `<data>` | `<description>` | `<description>` | `<evidence>` |

### 9.3 Kotlin Caching Strategy

| Feature | Cached data | Cache usage | Cache invalidation/update strategy | Evidence |
|---|---|---|---|---|
| `<feature>` | `<data>` | `<description>` | `<description>` | `<evidence>` |

---

## 10. Micro-optimization Strategies

> The sprint requires profiling before the micro-optimization, implementation of the optimization, and profiling after the optimization. The Wiki must show code and profiling results before and after.

### 10.1 Selected Feature or Component for Micro-optimization

| Platform | Feature / Component | Reason for optimization |
|---|---|---|
| Flutter / Kotlin | `<feature or component>` | `<justification>` |

### 10.2 Profiling Before Optimization

#### Flutter

- **Profiling tool used:** `<tool>`
- **Initial results:** `<screenshots / metrics>`

#### Kotlin

- **Profiling tool used:** `<tool>`
- **Initial results:** `<screenshots / metrics>`

### 10.3 Optimization Implementation

#### Flutter

- **Description of the optimization:** `<description>`
- **Code snippets:**

```dart
// Insert relevant Flutter code snippet
```

#### Kotlin

- **Description of the optimization:** `<description>`
- **Code snippets:**

```kotlin
// Insert relevant Kotlin code snippet
```

### 10.4 Profiling After Optimization

#### Flutter

- **Final results:** `<screenshots / metrics>`

#### Kotlin

- **Final results:** `<screenshots / metrics>`

### 10.5 Results Comparison

| Platform | Before optimization | After optimization | Improvement |
|---|---|---|---|
| Flutter | `<metric>` | `<metric>` | `<explanation>` |
| Kotlin | `<metric>` | `<metric>` | `<explanation>` |
