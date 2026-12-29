1. Where exactly did you use BullMQ in this project?

2. Why did you use both Sockets and Firebase notifications instead of just one?

3. How do you make sure live rider location updates go only to that specific customer?

4. What happens if two delivery partners tap Accept on the same order at the same time?

5. How did you stop a normal user or vendor from opening the Admin panel routes?

6. In Next.js, did you run into any hydration errors or caching issues with live order data?

7. When a new vendor signs up, how do they go from pending to actually receiving orders?

8. How are you handling image and document uploads during vendor onboarding?

9. What happens if a customer refreshes the page or loses internet mid-delivery?

10. What was the most annoying bug you had to fix while connecting all four panels?

1. Why did you use BullMQ instead of just running async functions or setTimeout in your Node.js server?

2. Why did you choose WebSockets over regular HTTP polling for live order tracking, and how did you use Socket rooms to isolate each order?

3. Since you already have WebSockets working, why did you also integrate Firebase Cloud Messaging (FCM)?

4. How do you handle authentication and Role-Based Access Control (RBAC) across your User, Vendor, Delivery, and Admin panels—including securing the WebSocket connection?

5. Walk me through your database schema and the exact order status lifecycle from the moment a user places an order until it is delivered.

6. What happens if two delivery partners click "Accept Order" at the exact same time? How did you prevent both from getting assigned?

7. In Next.js, how did you decide which pages or components should be Server Components (SSR) versus Client Components ("use client") across your panels?

8. During vendor onboarding, how did you handle uploading KYC documents and menu images, and how does Admin approval prevent unverified vendors from receiving orders?

9. What happens in your BullMQ worker if a background job fails—for instance, if Firebase throws an error while sending a notification?

10. If a customer or rider loses internet for 10 seconds or refreshes their browser mid-delivery, how does the UI sync back to the latest order status and location?

1. Your driver is connected to Node Server A and the customer is connected to Node Server B. How does the customer receive live GPS updates, and what happens when Server A crashes?

2. A BullMQ worker picks up an order-assignment or payout job, gets stalled because the event loop is blocked, and BullMQ hands that job to a second worker. How do you prevent double-assigning a driver or double-charging?

3. When a user places an order, you save it to the database and push a job to BullMQ. What happens if the database commit succeeds, the server crashes before queue.add() completes, and the order sits unfulfilled?

4. When a vendor gets a new order or a driver gets a dispatch ping, how do you coordinate Sockets and Firebase Cloud Messaging, and how do you detect dead sockets?

5. You broadcast a delivery request to five nearby drivers simultaneously. Two drivers tap 'Accept' within 10 milliseconds of each other. How does your backend guarantee only one wins?

6. If 5,000 active drivers send GPS pings every 3 seconds, are you writing every ping straight to your main database? How do you avoid killing disk IOPS?

7. You have User, Vendor, Driver, and Admin panels hitting the same backend. How do you stop a user from subscribing to someone else's order socket room or escalating privileges?

8. How did you split Server-Side Rendering (SSR), Client-Side Rendering (CSR), and caching across the User storefront versus the live Vendor/Admin dashboards?

9. Vendor onboarding involves KYC documents, bank details, menu creation, and Admin review. How did you model that workflow and secure uploaded documents?

10. If Firebase FCM or a third-party SMS/Maps provider goes down for 20 minutes during peak hours, how do you prevent BullMQ retries from exhausting Redis memory and delaying order dispatches?