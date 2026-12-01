# Business Management Applications

I developed these three web applications to practice turning everyday business processes into structured, database-backed systems. The projects cover inventory and purchasing, waitlist administration, and price management.

**C# · ASP.NET Core MVC (.NET 8) · Entity Framework Core · PostgreSQL · Razor**

## Projects at a glance

| Application | Business purpose | Features | Contribution |
| --- | --- | --- | --- |
| **[Inventory & Shopping List](#1-inventory--shopping-list-management)** | Stock and purchasing | Inventory records, product categories, expiration dates, shopping lists | **Teamwork** |
| **[Waitlist Management](#2-waitlist-management)** | Application administration | Create, display and edit waitlist records | Individual |
| **[Price List Management](#3-price-list-management)** | Product pricing | Create and display items, units of measure and amounts | Individual |

## 1. Inventory & Shopping List Management

This application brings inventory information and shopping requirements into two related operational workflows. I worked on this team project using ASP.NET Core MVC and PostgreSQL.

- Inventory: item name, amount, unit of measure, category and expiration date.
- Shopping list: item name, amount, unit of measure and category.
- Separate controllers and Razor views for displaying and adding records.

The data structure provides a foundation for future stock monitoring, procurement reporting and expiration tracking. Those analytics are potential extensions, not features implemented in the original application.

## 2. Waitlist Management

I built an application for maintaining waitlist entries and updating application information. The original model tracks a record identifier, date, child name and application date.

- Display existing entries.
- Register a new entry using a form.
- Edit an existing entry.

No personal records are included in this portfolio.

## 3. Price List Management

I built a smaller application to maintain a consistent list of item names, units of measure and amounts. This project demonstrates creating records, persisting them in the database and displaying them through a web interface.

## Application architecture

~~~mermaid
flowchart TD
    subgraph Applications["THREE INDEPENDENT APPLICATIONS"]
      direction LR
      F("Inventory & Shopping List")
      G("Waitlist Management")
      H("Price List Management")
    end
    F -.-> B
    G -.-> B
    H -.-> B
    subgraph Pattern["SHARED ARCHITECTURAL PATTERN"]
      direction TB
      A("Browser / user interface") --> B("Razor forms and views")
      B --> C("ASP.NET Core MVC controllers")
      C --> D("Entity Framework Core")
      D --> E[("PostgreSQL")]
    end
    classDef apps fill:#DBEAFE,stroke:#4475AD,color:#183A5A,stroke-width:1.5px;
    classDef ui fill:#DDF4F0,stroke:#18867C,color:#114B48,stroke-width:1.5px;
    classDef logic fill:#E9E3FA,stroke:#7865B5,color:#342665,stroke-width:1.5px;
    classDef data fill:#FCE9C8,stroke:#C58C36,color:#664511,stroke-width:1.5px;
    class F,G,H apps;
    class A,B ui;
    class C,D logic;
    class E data;
~~~

The diagram represents the shared architectural pattern, not a single integrated deployment. Each project is a separate application.

## What I take from these projects

My interest is in the connection between business operations and technology: understanding what information a process needs, organizing that information in a relational data model, and building an interface that makes it easier to enter and maintain records. These projects complement my cloud backend work on [PawData](https://github.com/americazarr/pawdata-portfolio).

## Source and privacy

[View original C# source excerpts](SOURCE_EXCERPTS.md).

This portfolio documents the original projects. Private configuration, database credentials, personal records, and generated build files are excluded. The projects are not presented as live applications or as production-ready systems.
