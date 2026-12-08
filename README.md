# Jeff Orr: CS 499 Computer Science Capstone ePortfolio

Welcome to my Computer Science Capstone ePortfolio. This site showcases my professional self-assessment, code review, and technical enhancements across software engineering, algorithms and data structures, and databases.

## Professional Self-Assessment

Going through the Computer Science program at Southern New Hampshire University and putting this CS 499 capstone ePortfolio together has completely changed how I look at building software. When I first started the program, my main goal on any assignment was simply getting the code to run without errors. Over time, my classes pushed me to think much deeper about why code is structured a certain way, how real users interact with it, and what happens when an application needs to grow. Building this ePortfolio gave me the chance to go back to my earlier work with fresh eyes, spot the weaknesses I did not notice the first time around, and turn those projects into something I am proud to show employers. My goal moving forward is to step into a software engineering role where I can build reliable, practical applications and keep learning from experienced teams.

A big part of my growth in this program had nothing to do with syntax and everything to do with communication and teamwork. Outside of the projects in this portfolio, courses like Software Development Lifecycle (CS 250) and Software Testing, Automation, and Quality Assurance (CS 320) taught me how Agile teams break down requirements, plan sprints, and document their work so everyone stays on the same page. I learned that writing good code is only half the job because you also have to explain your decisions clearly to teammates, managers, and clients who may not share a technical background. Recording my code review video and writing the narratives for this capstone gave me even more practice walking through technical problems in a clear and straightforward way.

My coursework also gave me a solid foundation in data structures, algorithms, software engineering, and databases. Earlier classes like Introduction to SQL and my core Java and C++ courses taught me how to design clean schemas, write modular code, and think carefully about performance trade offs instead of just picking the easiest solution. As I moved into full stack and mobile development, I learned how all of these pieces connect. A clean user interface does not mean much if the backend queries are slow or the data layer lets bad information slip into the database, so I focus on making sure the front end, application logic, and database all work well together.

Security is another area that became a major focus for me throughout the program. Instead of treating security as something to bolt on at the very end, I learned to look for potential weak spots early in the design process. That means validating input at the schema level, locking down backend routes, and following the principle of least privilege so users only have access to the actions they actually need. Thinking like someone who might try to misuse or bypass an application has made me a much more careful and dependable developer.

The artifacts below bring all of these skills together into one portfolio and show how my work meets the five CS 499 course outcomes. The portfolio starts with my code review video, where I walk through my original Travlr Getaways MEAN stack web application from CS 465 and my Warehouse Inventory Android application from CS 360 to explain what needed to be improved. In Enhancement One for Software Design and Engineering, I upgraded Travlr Getaways with full stack Role Based Access Control using staff and superadmin roles, JWT role claims, Express authorization middleware, and role aware Angular controls. In Enhancement Two for Algorithms and Data Structures, I upgraded the Warehouse Inventory Android app by building a custom Java Min Heap priority queue with a HashMap index along with Quicksort and Binary Search so users can immediately see low stock items and look up inventory by SKU or aisle. Finally, in Enhancement Three for Databases, I strengthened the Travlr Getaways MongoDB backend with Mongoose schema validation, unique trip codes, timestamps, compound and text indexes, server side search and sorting, and a MongoDB facet aggregation pipeline for real time trip analytics. Together, these projects show that I am ready to contribute across the stack and deliver well designed, secure software in a professional environment.

## Code Review

In this video, I walk through my existing artifacts, the Travlr MEAN stack web application (CS 465) and the Warehouse Inventory Android application (CS 360), identify areas for improvement, and outline my planned capstone enhancements.

[Watch My CS 499 Code Review Video](https://youtu.be/ji4AJUfLA9w)

## Enhancement One: Software Design and Engineering

For my Software Design and Engineering enhancement, I upgraded the Travlr Getaways MEAN stack web application that I originally built in CS 465 Full Stack Development. While the original app supported basic user login and trip management, every authenticated user received the exact same permissions, which meant any logged-in account could create or delete travel packages.

To address this architectural and security gap, I designed and implemented Role-Based Access Control (RBAC) across the full stack. On the backend, I added distinct staff and superadmin roles to the user model, embedded role claims directly inside signed JSON Web Tokens (JWTs), and built reusable authorizeRole Express middleware to enforce permissions at the API route level. On the frontend, I updated the Angular administration portal to decode user roles and dynamically show or hide controls so staff members can view and edit trips while only superadmins can add or delete them.

This enhancement strengthened the application's maintainability and security posture by applying the principle of least privilege across both the client and server layers. Working through the full-stack authorization flow also reinforced the importance of keeping UI controls and backend route protection strictly aligned so restricted actions cannot be bypassed through direct API calls.

- [View Original CS 465 Travlr Code](https://github.com/JeffOrr86/cs499-original-artifacts/tree/main/Orr_CS465_FinalProject_travlr)
- [View Enhanced Travlr Getaways Repository](https://github.com/JeffOrr86/travlr-capstone)

## Enhancement Two: Algorithms and Data Structures

For my Algorithms and Data Structures enhancement, I upgraded the Warehouse Inventory Android application that I originally built in CS 360 Mobile Architecture and Programming. The original app stored inventory records in a local SQLite database and displayed them in a basic list, which meant finding specific items or spotting low-stock products required scrolling or scanning through the entire list.

To improve how the app organizes and retrieves inventory data, I implemented custom data structures and algorithms in Java and wired them directly into the Android interface. I built `StockPriorityQueue.java`, a custom Min Heap priority queue backed by a `HashMap` index to prioritize items with the lowest stock quantities so warehouse staff can immediately see what needs restocking first. I also created `InventorySearchSort.java`, which implements Quicksort to sort inventory by SKU or aisle and Binary Search to locate matching items once the data is sorted. I integrated both components into `InventoryActivity.java` and updated the layout so users can switch between sorted views, low-stock priority ordering, and fast item lookups right inside the app.

This enhancement gave me hands-on practice choosing the right data structures for specific tasks and balancing their trade-offs, such as the cost of maintaining sorted order or heap structure versus faster lookups and priority retrieval. It also reinforced how core computer science fundamentals translate directly into a smoother, more responsive mobile user experience.

- [View Original CS 360 Warehouse Inventory Code](https://github.com/JeffOrr86/cs499-original-artifacts/tree/main/WarehouseInventoryApp)
- [View Enhanced Warehouse Inventory Android Repository](https://github.com/JeffOrr86/warehouse-inventory-capstone)

## Enhancement Three: Databases

For my Databases enhancement, I upgraded the MongoDB and Mongoose backend of the Travlr Getaways MEAN stack application (`app_api/models/travlr.js`, `app_api/controllers/trips.js`, and `app_api/routes/index.js`). The original database layer used a minimal schema with no field constraints, no update validation, no compound or text indexes, and only basic full collection queries.

To turn the backend into a stronger data layer, I added Mongoose schema validation, unique trip codes, automatic timestamps, and compound and text indexes to support faster querying. I expanded `GET /api/trips` with optional server side search, filtering, and sorting parameters, turned on `runValidators` during updates so invalid data cannot bypass schema rules, and built a `GET /api/trips/analytics` endpoint using a MongoDB `$facet` aggregation pipeline to calculate pricing summaries, resort breakdowns, and monthly trip counts in a single database query.

This enhancement strengthened my skills in NoSQL data modeling, indexing, and server side aggregation. Moving validation, filtering, and analytics directly into MongoDB improved data integrity and query performance while keeping the API clean and easy to maintain.

- [View Original CS 465 Travlr Code](https://github.com/JeffOrr86/cs499-original-artifacts/tree/main/Orr_CS465_FinalProject_travlr)
- [View Enhanced Travlr Getaways Repository](https://github.com/JeffOrr86/travlr-capstone)

## Capstone Repositories

### Enhanced Artifacts
- [Travlr Getaways MEAN Stack Application (CS 465)](https://github.com/JeffOrr86/travlr-capstone)
- [Warehouse Inventory Android Application (CS 360)](https://github.com/JeffOrr86/warehouse-inventory-capstone)

### Original Artifacts (Before Enhancements)
- [Original CS 465 Travlr Getaways Code](https://github.com/JeffOrr86/cs499-original-artifacts/tree/main/Orr_CS465_FinalProject_travlr)
- [Original CS 360 Warehouse Inventory Android Code](https://github.com/JeffOrr86/cs499-original-artifacts/tree/main/WarehouseInventoryApp)
