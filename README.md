# Online Pharmacy System

A comprehensive and scalable E-commerce backend platform built for pharmacy store management and seamless online medicine ordering.

## Features

- **Store & Medicine Management:** Organize and query categories, products, and branches efficiently.
- **Role-Based Authentication:** Secure user authentication utilizing JWT (JSON Web Tokens) with defined roles for Guest, Customer, and Admin interactions.
- **Dual Checkout Pipeline:** Supports completely frictionless checkout for Guests, while providing a rich point-earning checkout flow for Authenticated Users.
- **Momo API Integration:** Built-in connection to Momo E-Wallet Payment API with secure Webhook integration for instant payment status updates.
- **Customer Loyalty Program:** Includes dynamic points-accumulation calculation logic to reward loyal customers.

## Technology Stack

- **Framework:** C# .NET Core Web API
- **ORM:** Entity Framework Core
- **Database:** PostgreSQL / SQL Server
- **Authentication:** JWT (JSON Web Tokens)
- **External APIs:** Momo E-Wallet Payment API

## Requirements

- .NET Core SDK
- A relational database instance (PostgreSQL / SQL Server)
- Momo Sandbox environment keys (for testing payments)

## Setup and Installation

1. Navigate to the `quanlybanthuoc` directory.
2. Update the connection string inside `appsettings.json` or `appsettings.Development.json` with your database credentials.
3. Run Entity Framework migrations to setup the database schema:
   ```bash
   dotnet ef database update
   ```
4. Start the application:
   ```bash
   dotnet watch run
   ```

## Documentation

For a detailed guide on the online ordering flow and payment integrations, please refer to the documentation:
- [HUONG_DAN_DAT_HANG_ONLINE.md](./quanlybanthuoc/HUONG_DAN_DAT_HANG_ONLINE.md)
- [HUONG_DAN_MOMO.md](./quanlybanthuoc/HUONG_DAN_MOMO.md)
