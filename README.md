# Web Inventory Management System

A modern web-based inventory management system built with Laravel and Blade templates, featuring stock-in and stock-out tracking, user management, and approval workflows.

## Features

- **User Management**
  - User registration and authentication
  - Role-based access control (Admin/User)
  - User approval workflow (Approve/Reject)
  - User profile management

- **Stock In Management**
  - Record incoming stock/items
  - Track supplier information
  - View stock-in history
  - CRUD operations with confirmation dialogs

- **Stock Out Management**
  - Record outgoing stock/items
  - Track recipient information
  - View stock-out history
  - CRUD operations with confirmation dialogs

- **Dashboard**
  - Overview of inventory statistics
  - Quick access to all features

- **Modern UI/UX**
  - Responsive design with Tailwind CSS
  - SweetAlert2 confirmation dialogs
  - Clean and intuitive interface
  - Color-coded action buttons
  - Gradient-free solid color styling

## Tech Stack

- **Backend**: Laravel 11+
- **Frontend**: Blade Templates, Tailwind CSS 4.2
- **JavaScript**: SweetAlert2 for confirmations
- **Build Tool**: Vite
- **Database**: SQLite (configurable)

## Requirements

- PHP >= 8.2
- Composer
- Node.js >= 18
- NPM or Yarn

## Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd web-inventory