Kotlin Scenarios
1. Image Cache Store (Coil)
Feature: Every screen that displays product images or store logos uses Coil’s built-in multi-layer caching. This ensures that once an image is downloaded, it is reused instantly without consuming extra data or battery.

How it works: We use Coil’s AsyncImage across the entire application. Coil automatically manages two layers of caching:

Memory Cache: Decoded images are kept in the RAM. This makes scrolling back up a list or navigating back to a previously seen product feel instantaneous.

Disk Cache: The original compressed images are saved in the app's internal storage. This allows images to load even if the app is restarted or if the device is currently offline. When an image is requested, Coil checks RAM first, then Disk, and only makes a network request if the image is missing from both.

Where it’s used:

ProductScreen.kt: The main product image in the detail view.

LandingPageScreen.kt: The grid of "Recently Added" products.

StoreScreen.kt: The store’s logo displayed at the top of the screen.

Why Coil: Coil is the industry-standard library for Jetpack Compose. It is built on top of Kotlin Coroutines, allowing it to handle image fetching and caching in the background without any manual configuration, which keeps the UI thread free for rendering.

2. Product Stats LRU Cache (ProductCache)
Feature: When a user views a product's statistics (like view counts), the data is stored in a manual in-memory LRU cache. If the user opens the same product again during the same session, the stats appear instantly without an API call.

How it works: We implemented a custom ProductCache object using Android’s LruCache<String, ProductStats>.

The cache checks if the statistics for a specific productId already exist in memory.

Cache Hit: If found, the ViewModel updates the UI immediately and skips the network request.

Cache Miss: If not found, it fetches the data from the API and stores it in the cache for future use. This cache is "Session Scoped," meaning it lives in the RAM and is cleared when the application process is closed by the system.

Where to find it:

File: app/src/main/java/com/andeshub/data/local/ProductCache.kt

Used in: ProductViewModel.kt, method loadProductStats().

Parameters and Decisions (20% Rule):

Dynamic Sizing: Instead of a fixed number, we calculate the cache size as 20% of the available RAM (maxMemory / 5). This is a critical design decision to prevent Out of Memory (OOM) errors on devices with low resources.

Key: The productId string is used as the unique identifier for each cache entry.

Value: The ProductStats data object containing views and interaction data.

Why LRU: The "Least Recently Used" algorithm ensures that the app only keeps the most relevant data in memory. When the 20% memory limit is reached, the oldest (least viewed) product stats are automatically removed to make room for new ones.