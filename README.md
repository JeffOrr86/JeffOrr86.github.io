# Jeff Orr: CS 499 Computer Science Capstone ePortfolio

Welcome to my Computer Science Capstone ePortfolio. This site showcases my code review and technical enhancements across software engineering, algorithms and data structures, and databases.

## Code Review

In this video, I walk through my existing artifacts, the Travlr MEAN stack web application (CS 465) and the Warehouse Inventory Android application (CS 360), identify areas for improvement, and outline my planned capstone enhancements.

[Watch My CS 499 Code Review Video](https://youtu.be/ji4AJUfLA9w)

## Enhancement One: Software Design and Engineering

For my Software Design and Engineering enhancement, I upgraded the Travlr Getaways MEAN stack web application that I originally built in CS 465 Full Stack Development. While the original app supported basic user login and trip management, every authenticated user received the exact same permissions, which meant any logged-in account could create or delete travel packages.

To address this architectural and security gap, I designed and implemented Role-Based Access Control (RBAC) across the full stack. On the backend, I added distinct staff and superadmin roles to the user model, embedded role claims directly inside signed JSON Web Tokens (JWTs), and built reusable authorizeRole Express middleware to enforce permissions at the API route level. On the frontend, I updated the Angular administration portal to decode user roles and dynamically show or hide controls so staff members can view and edit trips while only superadmins can add or delete them.

This enhancement strengthened the application's maintainability and security posture by applying the principle of least privilege across both the client and server layers. Working through the full-stack authorization flow also reinforced the importance of keeping UI controls and backend route protection strictly aligned so restricted actions cannot be bypassed through direct API calls.

[View the Enhanced Travlr Getaways Repository](https://github.com/JeffOrr86/travlr-capstone)

## Enhancement Two: Algorithms and Data Structures

For my Algorithms and Data Structures enhancement, I upgraded the Warehouse Inventory Android application that I originally built in CS 360 Mobile Architecture and Programming. The original app stored inventory records in a local SQLite database and displayed them in a basic list, which meant finding specific items or spotting low-stock products required scrolling or scanning through the entire list.

To improve how the app organizes and retrieves inventory data, I implemented custom data structures and algorithms in Java and wired them directly into the Android interface. I built `StockPriorityQueue.java`, a custom Min Heap priority queue backed by a `HashMap` index to prioritize items with the lowest stock quantities so warehouse staff can immediately see what needs restocking first. I also created `InventorySearchSort.java`, which implements Quicksort to sort inventory by SKU or aisle and Binary Search to locate matching items once the data is sorted. I integrated both components into `InventoryActivity.java` and updated the layout so users can switch between sorted views, low-stock priority ordering, and fast item lookups right inside the app.

This enhancement gave me hands-on practice choosing the right data structures for specific tasks and balancing their trade-offs, such as the cost of maintaining sorted order or heap structure versus faster lookups and priority retrieval. It also reinforced how core computer science fundamentals translate directly into a smoother, more responsive mobile user experience.

[View the Enhanced Warehouse Inventory Android Repository](https://github.com/JeffOrr86/warehouse-inventory-capstone)

## Capstone Repositories

- [Travlr Getaways MEAN Stack Application (CS 465)](https://github.com/JeffOrr86/travlr-capstone)
- [Warehouse Inventory Android Application (CS 360)](https://github.com/JeffOrr86/warehouse-inventory-capstone)

