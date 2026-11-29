# Roland Orr: CS 499 Computer Science Capstone ePortfolio

Welcome to my Computer Science Capstone ePortfolio. This site showcases my code review and technical enhancements across software engineering, algorithms and data structures, and databases.

## Code Review

In this video, I walk through my existing artifacts, the Travlr MEAN stack web application (CS 465) and the Warehouse Inventory Android application (CS 360), identify areas for improvement, and outline my planned capstone enhancements.

[Watch My CS 499 Code Review Video](https://youtu.be/7Usqow1_24k)

## Enhancement One: Software Design and Engineering

For my Software Design and Engineering enhancement, I upgraded the Travlr Getaways MEAN stack web application that I originally built in CS 465 Full Stack Development. While the original app supported basic user login and trip management, every authenticated user received the exact same permissions, which meant any logged-in account could create or delete travel packages.

To address this architectural and security gap, I designed and implemented Role-Based Access Control (RBAC) across the full stack. On the backend, I added distinct staff and superadmin roles to the user model, embedded role claims directly inside signed JSON Web Tokens (JWTs), and built reusable authorizeRole Express middleware to enforce permissions at the API route level. On the frontend, I updated the Angular administration portal to decode user roles and dynamically show or hide controls so staff members can view and edit trips while only superadmins can add or delete them.

This enhancement strengthened the application's maintainability and security posture by applying the principle of least privilege across both the client and server layers. Working through the full-stack authorization flow also reinforced the importance of keeping UI controls and backend route protection strictly aligned so restricted actions cannot be bypassed through direct API calls.

[View the Enhanced Travlr Getaways Repository](https://github.com/JeffOrr86/travlr-capstone)

## Capstone Repositories

- [Travlr Getaways MEAN Stack Application (CS 465)](https://github.com/JeffOrr86/travlr-capstone)
