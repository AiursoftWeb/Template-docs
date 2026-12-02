# Aiursoft Template Docs

## Features

* **Multiple Database Provider Support:** Easily switch between database providers, including SQLite, MySQL, SQL Server, and an in-memory database for testing.
* **OpenID Connect Integration:** Seamlessly integrate with any OpenID Connect provider, with automatic role synchronization.
* **RBAC Authorization:** A built-in Role-Based Access Control (RBAC) system for fine-grained permission management.
* **Dynamic Navigation Bar:** The navigation bar automatically adjusts based on user roles and permissions.
* **Consistency validation:** Models are validated on both client and server sides based on data annotations.
* **AI-Powered Translations:** Automatic, AI-driven translation into 28 languages using Dotlang. See [Localization with Dotlang](./Features/Localization.md) for extraction rules and common pitfalls.
* **Comprehensive Documentation:** Includes extensive documentation and practical examples to get you started quickly.
* **Built-in User Management:** A complete solution for user authentication and profile management.
* **Automatic dependency injection:** All dependencies are automatically registered and always available via constructor injection.
* **Integrated File Management:** Features a built-in file management system with automatic avatar compression and privacy protection.
* **Responsive Design:** A fully responsive layout that looks great on both desktop and mobile devices.
* **Automatic Dark Mode:** Smart dark mode that adapts to the user's system settings.
* **Dockerized for Easy Deployment:** Comes with Docker support for simplified and consistent deployments.
* **Robust Integration Testing:** Effortlessly write integration tests using in-memory databases, temporary file systems, built-in mocking, and real-world HTTP request simulation.
* **Automatic Time Zone Handling:** Develop exclusively in UTC while the system automatically converts and displays dates in the user's local time zone.
* **Background Job Processing:** "Fire-and-forget" support for long-running tasks (like emails or AI), featuring a GUI for queue management, parallel processing, and cancellation.
* **Scheduled Task Management:** Handle recurring jobs like cleanup and synchronization with a comprehensive GUI for monitoring execution history and logs.
* **Smart Configuration Overrides:** Supports both environment variables and database-backed settings, with automatic priority given to environment variables for seamless overrides.
* **Production-Grade API Key Management:** Standardized [API Key design and UX baseline](./Features/ApiKeys.md) covering SHA-256 hash-only storage, 100-year expiration caps, atomic usage telemetry, non-rotating edits, and zero-dependency client-side search, sort, and pagination.

## Getting Started

We strongly suggest getting started by following our [Quick tutorial](./Tutorial/before.md) to set up a basic project.

Content:

* [Before You Start](./Tutorial/before.md)
* [Step 1 - Create a New Project](./Tutorial/step1.md)
* [Step 2 - Add and Debug Third-Party Libraries](./Tutorial/step2.md)
* [Step 3 - Add a New Page](./Tutorial/step3.md)
* [Step 4 - Add a New Data Model and Modify the Database Schema](./Tutorial/step4.md)
* [Step 5 - Save Data to the Database](./Tutorial/step5.md)
* [Step 6 - Admin Dashboard and New Permissions](./Tutorial/step6.md)
* [Step 7 - Add New Configuration Items and Support Environment Variables](./Tutorial/step7.md)
* [Step 8 - Add Custom Validation](./Tutorial/step8.md)
* [Step 9 - Allow Users to Upload Files from the Frontend](./Tutorial/step9.md)
* [Step 10 - Soft Delete and Recycle Bin, Based on Background Tasks](./Tutorial/step10.md)
* [Step 11 - Add Personal API Keys and an HTTP API](./Tutorial/step11.md)
* [Step 12 - Localize the Application for a Global Audience](./Tutorial/step12.md)
* [Step 13 - Deploy the Application to a Real Server](./Tutorial/step13.md)
* [Step 14 - Post-Tutorial Exercises](./Tutorial/step14.md)
