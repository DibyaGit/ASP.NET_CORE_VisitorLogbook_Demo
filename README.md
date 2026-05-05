# Visitor Logbook

A lightweight ASP.NET Core application demonstrating core web development concepts, including form handling, model binding, and custom HTTP pipeline middleware.

## Overview

This project serves as a practical implementation of a Razor Pages web application. It allows users to submit their name and reason for visiting via a web form, instantly updating a live visitor ledger. 

## Key Features

* **Custom Middleware:** Intercepts the HTTP request pipeline to log real-time web traffic and page visits directly to the server console.
* **Razor Pages Architecture:** Utilizes page-focused routing to handle both UI generation (HTML/C#) and backend logic processing.
* **Model Binding:** Automatically maps HTML form inputs directly to backend C# data models.
* **Data Validation:** Implements Data Annotations to enforce required fields and prevent invalid form submissions.

## Technology Stack

* **Framework:** ASP.NET Core (.NET 8 / .NET 9)
* **Language:** C#
* **Frontend:** HTML, Bootstrap CSS

## Quick Start

To run this project locally, ensure you have the .NET SDK installed, then execute the following commands in your terminal:

```bash
# Clone the repository
git clone <your-repository-url>

# Navigate to the project directory
cd VisitorLogbook

# Build and run the application
dotnet run
