# 📦 InventorySystem-v2


> A robust, scalable, and user-friendly Inventory Management System designed to streamline stock tracking, order management, and sales reporting.

---

## 📖 Table of Contents
- [About the Project](#-about-the-project)
- [Key Features](#-key-features)
- [Tech Stack](#-tech-stack)
- [Getting Started](#-getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
- [Usage](#-usage)
- [Roadmap](#-roadmap)
- [Contributing](#-contributing)
- [License](#-license)
- [Contact](#-contact)

---

## 🚀 About the Project

**InventorySystem-v2** is the second iteration of our inventory management solution, rebuilt from the ground up to offer better performance, enhanced security, and a more intuitive user interface. 

This system is designed for small to medium-sized businesses to help them:
*   Eliminate manual stock counting errors.
*   Track product movements in real-time.
*   Generate insightful sales and purchase reports.
*   Manage suppliers and customers efficiently.

---

## ✨ Key Features

*   **📊 Interactive Dashboard**: Real-time overview of total stock, recent sales, and low-stock alerts.
*   **📦 Product Management**: CRUD operations for products, categories, and brands with barcode support.
*   **🛒 Stock Control**: Track Stock-In (Purchases) and Stock-Out (Sales) with automated adjustments.
*   **👥 User Management**: Role-based access control (Admin, Manager, Staff).
*   **QK Supplier & Customer Modules**: Maintain detailed directories of all business partners.
*   **📈 Advanced Reporting**: Exportable reports (PDF/CSV) for daily sales, profit/loss, and inventory valuation.
*   **🔔 Low Stock Alerts**: Automated notifications when items fall below a defined threshold.

---

## 🛠 Tech Stack

This project is built using modern web technologies to ensure scalability and maintainability.

| Component | Technology |
| :--- | :--- |
| **Frontend** | Angular - 16 |
| **Backend** | Node.js |
| **Database** | PostgreSQL |
| **Styling** | CSS |
| **Authentication** | JWT |

---

## 🏁 Getting Started

Follow these instructions to set up the project locally on your machine.

### Prerequisites

Ensure you have the following installed:
*   **Git**: [Download Git](https://git-scm.com/)
*   **Node.js** (if using JS): [Download Node](https://nodejs.org/)
*   **Composer** (if using PHP): [Download Composer](https://getcomposer.org/)
*   **Database**: Ensure your local database server (PostgreSQL) is running.

### Installation

1.  **Clone the repository**
    ```bash
    git clone https://github.com/AnikShahrier/InventorySystem-v2.git
    cd InventorySystem-v2
    ```

2.  **Install Dependencies**
    *   *For Node/Angular*
        ```bash
        npm install
        # or
        yarn install
        ```
    *   *For composer:*
        ```bash
        composer install
        npm install
        ```

3.  **Environment Configuration**
    *   Rename the example environment file:
        ```bash
        cp .env.example .env
        ```
    *   Open `.env` and configure your database credentials:
        ```env
        DB_HOST=127.0.0.1
        DB_PORT=3306
        DB_DATABASE=inventory_v2
        DB_USERNAME=root
        DB_PASSWORD=
        ```


5.  **Run the Application**
    ```bash
    # Development mode
    npm run dev
    # and
    ng serve
    ```

    Visit `http://localhost:3000` (or `http://localhost:8000`) in your browser.

---

## 🖥 Usage

Once the application is running, you can log in with the default administrative credentials (if seeded):

*   **URL**: `/login`
*   **Email**: `admin@example.com`
*   **Password**: `password` *(Change this immediately after deployment)*

### Common Commands

| Command | Description |
| :--- | :--- |
| `npm start` | Runs the app in production mode. |
| `npm run build` | Builds the app for production. |
| `npm test` | Runs unit tests. |
| `npm run lint` | Fixes code formatting issues. |

---

## 🗺 Roadmap

- [x] Core Inventory CRUD
- [x] User Authentication
- [ ] Dark Mode Support
- [ ] Multi-language Support (i18n)
- [ ] Mobile App Integration (React Native)

---

## 🤝 Contributing

Contributions are what make the open-source community such an amazing place to learn, inspire, and create. Any contributions you make are **greatly appreciated**.

1.  Fork the Project
2.  Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3.  Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4.  Push to the Branch (`git push origin feature/AmazingFeature`)
5.  Open a Pull Request

---

## 📄 License

Distributed under the **MIT License**. See `LICENSE` for more information.

---

## 📞 Contact

**Anik Shahrier** - [GitHub Profile](https://github.com/AnikShahrier)

Project Link: [https://github.com/AnikShahrier/InventorySystem-v2](https://github.com/AnikShahrier/InventorySystem-v2)
