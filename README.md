# StoreScores

A centralized platform to help customers avoid scams by allowing them to rate, review, and report online shops in Bangladesh. Verified seller badges can be earned by businesses, while allowing users to report fraud may help identify unreliable sellers.

StoreScores (Online Shop Reviewing System) is a C# Windows Forms desktop application backed by Microsoft SQL Server, built as a course project for **CSC2210: Object Oriented Programming 2** at American International University–Bangladesh (AIUB).

## Features

- **User management** for Admins, Platform Moderators, Shop Admins and Regular Users
- **Reviews**: rate and review products or shops with a text description
- **Reports**: flag inappropriate reviews, shops or products for moderators to handle
- **Shop and product management**: shop admins keep their shop details and product listings up to date
- **Subscriptions**: shop admins buy plans to get premium status and more visibility
- **Moderation tools**: moderators filter reports by status (Pending / Resolved) and act on them
- **Browsing**: category-based shop listings and searching shops by product

## User roles

| Role | What they can do |
|------|------------------|
| Admin | Add, update and remove Platform Moderator and Shop Admin accounts; full platform-level control |
| Platform Moderator | Review user-submitted reports and resolve them |
| Shop Admin | Create and manage a shop profile and products, view its reviews, report misleading reviews, buy subscriptions |
| Regular User | Review products and shops, report content, track their own reviews and reports |

## Tech stack

- C# / .NET Windows Forms
- Microsoft SQL Server (normalized relational schema)
- Visual Studio

## Getting started

1. Clone the repository:
   ```bash
   git clone https://github.com/SadiSalman/StoreScores.git
   ```
2. Create the database in SQL Server by running `databaseSchemas.sql`.
3. Open `Online Shops Reviewing System.sln` in Visual Studio.
4. Update the database connection string in the project to point to your SQL Server instance.
5. Build and run the solution.

## Project structure


StoreScores/
├── Online Shops Reviewing System/      # Application source (forms, logic)
├── Online Shops Reviewing System.sln   # Visual Studio solution
├── databaseSchemas.sql                 # Database schema
└── README.md


