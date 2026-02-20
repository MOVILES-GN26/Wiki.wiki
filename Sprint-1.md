
## 1. Problem:

At Universidad de los Andes, many students frecuently need to buy or sell useful items. These items may be either new or used, and they are often exchanged within the university community due to convince, affordability, and practicality. In many cases, some products are specific to particular courses or academic programs. For example, certain textbooks, lab materials, calculators, or specialized equipment are required only for one semester or a single subject. Once students complete the course, these items are no longer necessary, creating a natural opportunity to resell them to other students who will take the same class in future semesters. This generates a recurring cycle of supply and demand within the university.

However, students currently rely on general-purpose platforms such as Instagram or WhatsApp to carry out these transactions. While these tools are widely used, they are not designed to function as structured marketplaces. As a result, it becomes difficult for buyers to find specific items, since posts are mixed with unrelated content and there are no proper filtering, categorization, or search tools.

From the seller’s perspective, the process is also inefficient. In order for a product to be seen, students often need to repost multiple times, share in different group chats, or constantly bump their posts so that potential buyers can notice them. Even then, visibility is not guaranteed, and items can easily get lost in the flow of messages or stories.

Additionally, these platforms lack verification mechanisms to confirm whether the other person involved in the transaction is actually an Andes student. This creates significant concerns regarding security, trust, and personal safety. Without institutional authentication or exclusive access control, students are exposed to risks such as scams, fraud, identity misrepresentation, or unsafe in person meetings.

As a result, although there is a clear and continuous demand for peer-to-peer commerce within the university community, the current solutions are inefficient, disorganized, and insecure.


## 2. Proposed solution

To address the insecurity, inefficiency, and lack of structure in current peer-to-peer transactions, we propose the development of a secure and exclusive marketplace application designed specifically for Universidad de los Andes students. The platform will function as a centralized digital marketplace where students can safely buy and sell new or used products within their own university community.

 **1. Secure and Verified Access:**

The app will require authentication using a Uniandes institutional email address. This ensures that every user is a verified member of the university community. Additionally, the platform will offer the option to log in using NFC technology through the official Uniandes student ID card. By simply tapping their student card on their mobile device, users can securely access their accounts, adding an extra layer of convenience and identity validation.

By restricting access exclusively to verified students through institutional email and NFC-based ID authentication, the platform significantly reduces the risk of scams, identity fraud, and unsafe interactions with strangers.

This directly addresses and solves the current problem of insecurity present in platforms like Instagram or WhatsApp.

 **2. Structured Marketplace with Smart Search:**

Unlike social media platforms, the app will include:

* Product categories (Books, Electronics, Furniture, Supplies, etc.)

* Filters by subject, category, price range and major

* Search bar to find specific items quickly

* Tags for course-specific materials 

This makes it much easier for buyers to find the exact item they need — especially products that are unique to certain courses and only useful for one semester. This eliminates the inefficiency of scrolling through unrelated posts or missing items in group chats.

 **3. Improved Visibility for Sellers:**

Sellers will be able to:

* Create structured product listings with images, descriptions, and price

* Keep listings active until sold

* Connect directly with the seller via WhatsApp
  
This removes the need to constantly repost content and increases the probability of successful transactions.

 **4. Sustainable Academic Exchange Ecosystem:**

The platform supports a continuous cycle of buying and reselling academic materials. Students who complete a course can easily sell their books or materials to others who will take the class in the future, promoting affordability, sustainability, and community collaboration.

## 3. Revenue model:

The platform will operate under an advertising-based revenue model. Instead of charging students a commission per transaction, the app will remain free to use and generate revenue through targeted advertisements and strategic partnerships.

Since the platform is exclusively designed for Universidad de los Andes students, it creates a highly specific and valuable audience segment. This makes it attractive for businesses that want to reach university students directly.

* Revenue will be generated through:

* Sponsored posts from student-oriented brands (cafeterias, bookstores, tutoring services, tech stores, etc.)

* Banner advertisements within the app

* Featured listings for student entrepreneurs or small businesses inside the university

* Partnerships with campus-related services

This model ensures that:

- Students can use the platform without additional transaction costs.

- The buying and selling process remains simple and frictionless.

- The platform remains sustainable without requiring a payment gateway.

Additionally, since transactions may be completed externally (e.g., via bank transfer or direct payment between students), relying on commissions would be difficult to enforce. Therefore, an advertising-based model is more realistic and scalable for the initial stage of the platform.

## 4. Value proposal:

# PAS:


# Context canvas: 


# Personas:


# Empathy maps: 


# Business questions:

**Type 1:** 

- What is the average latency (in milliseconds) for the receipt-based verification system to confirm a successful image upload?

**Type 2:** 

- What are the most frequent search terms that return zero results in the marketplace?

- For a posted product, how many total views has it received, and how many of those views resulted in a contact with the seller?

- For a user who has posted a product, how many days have passed since the last interaction (view or message) with that product?

- Which filters (price, condition, faculty, product type) are used most frequently by users?

**Type 3:** 

- How many users are entering to a product from the seller profile in comparison to the catalog or search bar?

- What percentage of purchases completed in the last 30 days had at least one direct contact between buyer and seller prior to the purchase?

- What percentage of users prefer NFC login over email authentication?

**Type 4:** 

- How many potential buyers ultimately completed the purchase of the product they initially showed interest in?
- Which product categories generate the highest total transaction value per month?

**Type 5:** 

- How do the amounts of each purchase behave according to the categories? (Combine Type 1 to track telemetry data on money spent in the app and Type 4 to benefit from data that discriminates and compares earnings in different categories to properly focus future efforts.)

# VD Map

# Functional scenarios

**1. Functional scenario: Buying a second-hand Italian textbook**
- Persona Action: 

Mariana opens the app at the beginning of the semester to find an affordable Italian textbook. She logs in using her Uniandes email, searches for “Italian Level 1”, and applies filters by subject (Italian) and price range. After finding a relevant listing, she opens it and messages the seller to ask about the book’s condition and availability. Once the seller responds, Mariana taps Buy to start the purchase flow. The app shows the seller’s payment details (e.g., bank account information) and Mariana completes the transfer outside the app. Then, she uploads the payment receipt as proof of payment. Finally, she waits for the seller’s confirmation and selects Edificio ML as the pickup location to complete the exchange.

- System Reaction:

The system verifies Mariana’s identity, retrieves and displays filtered listings sorted by recency, and enables secure in-app messaging. When Mariana initiates the purchase, the system creates a transaction record, displays the seller’s payment information, and allows receipt upload. The system stores the receipt, notifies the seller to review it, and updates the transaction status once the seller confirms payment. Finally, the system records the selected pickup location (Edificio ML) and confirms the agreed exchange details for both users.

- Context:

Beginning of semester, High demand for academic materials, User connected via campus Wi-Fi, Payment is completed externally (bank transfer) and proof is uploaded to the app


**2. Funtional scenario: Selling used academic materials**

- Persona action: 

After finishing her Microeconomics course, Mariana decides to sell her used textbook. She logs into the app using NFC authentication with her Uniandes student ID. She creates a new listing, uploads photos using her phone camera, writes a short description of the book’s condition, sets a price, and publishes the product.

Later, a buyer contacts her through the in-app messaging system to ask about the book’s condition. After answering the questions, Mariana receives a purchase request. The app notifies her that the buyer has uploaded a payment receipt. Mariana reviews the receipt and confirms that she has received the transfer in her bank account. She then selects the preferred delivery method, in this case, an in-person exchange at Edificio ML, and agrees on a meeting time. Finally, she delivers the book and marks the transaction as completed in the app.

- System Reaction: 

The system verifies Mariana’s identity via NFC authentication and stores her product listing in the database. It processes and compresses uploaded images to optimize storage and publishes the listing in the marketplace.

When a buyer sends a purchase request, the system creates a transaction record and notifies Mariana once the buyer uploads a payment receipt. The system stores the receipt securely and updates the transaction status to “Pending Seller Confirmation.” After Mariana confirms the payment, the system updates the status to “Confirmed,” enables delivery coordination, and records the selected delivery method and meeting location. Once Mariana marks the transaction as completed, the system updates the transaction log and archives the record.

- Context: 

She is at home using mobile data, Normal device performance, Stable internet connection, Payment is completed externally via bank transfer, Delivery is coordinated within campus



# QS quality scenarios

| Scenario name | Resilient Transaction under Intermittent Connectivity   |
| - | - |
| Quality attributes | Eventual Connectivity, Data Integrity, Resilience, UX Responsiveness |
| App status and context | Mariana is in the "Purchasing Flow." she has just uploaded the payment receipt for the Italian book. The app is in the "Uploading/Processing" state. | 
| Changes in the context | Mariana enters an elevator in the ML building or walks into a basement lab. The Wi-Fi signal drops completely and her mobile data is toggled off to save battery. She closes the app accidentally while switching tasks. |
| System reactionb | The app's local database persists the transaction state and the image file path. Instead of showing a "404 Error" or losing the progress, the app queues the upload. Once a connection is re-established, the system automatically resumes the upload in the background, notifies Mariana via a local push notification that the "Receipt was successfully sent," and ensures the seller receives the notification without Mariana having to re-upload. | 



| Scenario name | High Memory Pressure & Resource Constraints|
| - | - |
| Quality attributes | Performance, Scalability, GUI Responsiveness, Reliability |
| App status and context | The marketplace is under "High Load" (it's the first week of the semester). Santiago is using an older Android device with low available RAM and 5% battery. | 
| Changes in the context | Santiago tries to open the app while 10 other apps are open in the background. The system is critically low on memory (RAM) and the processor is throttled due to the low battery.  |
| System reactionb | The app's image loader detects the low-memory state and downsamples the images. The UI remains responsive by utilizing "Lazy Loading" for the list. If the OS tries to kill the process, the app saves the "Search State" (filters and keywords) so that when Santiago re-opens it, he is exactly where he left off instead of the Splash Screen. The app also disables heavy animations to conserve the remaining 5% battery. | 