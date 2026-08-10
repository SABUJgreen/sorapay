# SaroPay - Modern Banking & Peer-to-Peer Fintech Web Application

SaroPay is a fully featured, modern peer-to-peer (P2P) banking and financial technology application built with Python and Django. Designed with a sleek, responsive user interface, it provides users with a comprehensive set of features to simulate real-world digital banking operations, account verification, peer-to-peer fund transfers, payment requests, and virtual credit card management.

<img src="README_image.png" alt="SaroPay Home Page Banner" width="100%"/>

---

## 📌 Table of Contents
1. [Overview & Purpose](#-overview--purpose)
2. [The Problem & SaroPay's Solution](#-the-problem--saropays-solution)
3. [Key Features in Detail](#-key-features-in-detail)
4. [Technology Stack](#-technology-stack)
5. [Installation & Local Setup Guide](#-installation--local-setup-guide)
6. [Project Structure](#-project-structure)
7. [Licensing & Contact](#-licensing--contact)

---

## 🔍 Overview & Purpose

SaroPay was built to demonstrate how a modern digital banking platform manages secure transaction flows, peer-to-peer ledger balances, virtual card provisioning, and Know Your Customer (KYC) workflows. It serves as an interactive fintech system that bridges the gap between complex banking backend requirements and a beautiful, intuitive frontend user experience.

### Why this was built:
* **Fintech Architecture Study**: To design a robust database schema for processing peer-to-peer financial ledger transactions without discrepancies.
* **Interactive Learning**: To implement real-world web application practices such as secure session-based authentication, user verification cycles, and virtual asset provisioning.
* **Portfolio Showcase**: A state-of-the-art fintech portfolio project demonstrating backend logic, Django framework expertise, database relationship mapping, and responsive frontend styling.

---

## 💡 The Problem & SaroPay's Solution

### The Problem:
Traditional banking and peer-to-peer payment systems are often black boxes, featuring complicated user verification flows, slow peer-to-peer transfer updates, and isolated virtual card management. Developers and users looking to understand the underlying mechanics of transaction ledgers, request-settlement loops, and card funding mechanisms are met with high complexity and poor transparency.

### How SaroPay Solves It:
* **Instant Ledger Transfers**: SaroPay uses a highly reliable transfer model that instantly updates the sender's and receiver's account balances within a atomic transaction, preventing double-spending or balance mismatch issues.
* **Closed-Loop Payment Requests**: It introduces an intuitive request-and-settle loop. Users can request funds directly using account numbers, and recipients can review, settle (pay), or reject requests in real-time.
* **Virtual Credit Card Simulation**: Rather than relying on external banking sandbox APIs, SaroPay implements a virtual credit card system allowing users to instantly generate cards, load funds from their main account, or withdraw money back to their primary balance.
* **KYC Integration**: Built-in verification flow that blocks advanced actions until the user completes their profile, simulating industry-standard compliance.

---

## 🛠️ Key Features in Detail

### 1. User Authentication & Authorization (`userauths`)
* **Secure Sign-Up**: Multi-field registration requiring unique email address and username validation.
* **Sign-In / Sign-Out**: Secure Django session-based login and logout with redirect guards protecting dashboard areas.

### 2. Dashboard & Account Overview (`account`)
* **Visual Account Status**: Real-time display of primary account balance, active currency, unique generated account number, and KYC status.
* **Recent Activity Feed**: Quick dashboard overview of the latest debit, credit, card, and request transactions.

### 3. KYC (Know Your Customer) Compliance
* **Identity Verification**: Profile form fields including full name, mobile number, date of birth, identity card uploads, and country select.
* **Account Activation**: Submitting the KYC verification enables full features, moving the account status from "Review" or "Unverified" to "Active".

### 4. Peer-to-Peer Fund Transfers (`core`)
* **Account Lookup**: Search functionality to find active accounts by entering their unique account number.
* **Interactive Transfer Wizard**: Inputs to specify the transfer amount, description, and review recipient details.
* **Verification & Execution**: Real-time balance checks to ensure the sender has sufficient funds, followed by processing screen and final transfer receipts.

### 5. Payment Request & Settlement Loop
* **Request Funds**: Search another user's account and submit a detailed payment request specifying the amount and purpose.
* **Settlement Panel**: A dedicated incoming request log where users can view pending requests.
* **Actionable Settlements**: Choose to approve (instantly deducts from the user's account and credits the requester) or delete/reject the request.

### 6. Virtual Credit Cards
* **Card Issuing**: Generate virtual credit cards instantly with custom card numbers, CVVs, and expiry dates.
* **Fund Card**: Move funds from the primary bank account balance to the virtual credit card.
* **Withdraw from Card**: Return card funds back to the primary account balance.
* **Card Deletion**: Instantly remove cards when no longer needed.

### 7. Administrative Controls (`django-jazzmin`)
* A modernized and themeable admin dashboard powered by `django-jazzmin` for easy management of transactions, accounts, users, and KYC records.

---

## 💻 Technology Stack

* **Backend Framework**: Django 4.2.2 (Python)
* **Frontend**: Bootstrap 5, Custom CSS, and Vanilla JavaScript (fully responsive layouts for desktop, tablet, and mobile devices)
* **Database**: SQLite (default for development/local testing), PostgreSQL (fully supported via `psycopg2` and `dj-database-url` for production)
* **Static & Media Storage**: 
  * **Local**: Local filesystem storage with Django Static files and WhiteNoise serving.
  * **Production**: AWS S3 (via `django-storages` and `boto3` integrations).
* **Identifier Generation**: `shortuuid` for creating concise, clean transaction IDs and account numbers.
* **Admin Customization**: `django-jazzmin` for a professional-grade administration control panel.

---

## 🚀 Installation & Local Setup Guide

Follow these steps to run SaroPay locally on your machine:

### Prerequisites:
* Python 3.9 or higher installed.
* Git installed.

### Step-by-Step Setup:

1. **Clone the Repository**:
   ```bash
   git clone git@github.com:SABUJgreen/sorapay.git
   cd sorapay
   ```

2. **Create a Virtual Environment**:
   ```bash
   # On macOS/Linux
   python3 -m venv venv

   # On Windows
   python -m venv venv
   ```

3. **Activate the Virtual Environment**:
   ```bash
   # On macOS/Linux
   source venv/bin/activate

   # On Windows (PowerShell)
   .\venv\Scripts\Activate.ps1

   # On Windows (Command Prompt)
   .\venv\Scripts\activate.bat
   ```

4. **Install Dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

5. **Set Environment Variables**:
   Create a `.env` file at the project root (or set them directly in your environment):
   ```env
   SECRET_KEY=your-custom-django-secret-key
   ```
   *(Note: For local testing, if `SECRET_KEY` is not defined in the environment, you must set one to prevent Django startup errors).*

6. **Run Database Migrations**:
   ```bash
   python manage.py migrate
   ```

7. **Create a Superuser (Admin Account)**:
   ```bash
   python manage.py createsuperuser
   ```
   Follow the prompts to configure an admin email, username, and password.

8. **Start the Development Server**:
   ```bash
   python manage.py runserver
   ```

9. **Access the Application**:
   * Open your browser and navigate to `http://127.0.0.1:8000/`.
   * Access the admin interface at `http://127.0.0.1:8000/access2023/`.

---

## 📁 Project Structure

```text
├── core_apps/
│   ├── account/          # Account management, KYC models, profile registration views
│   ├── core/             # P2P transfers, payment requests, credit card features, ledger models
│   └── userauths/        # Custom user authentication models and login/registration views
├── media/                # User uploaded media assets (KYC verification documents, photos)
├── saropay/              # Main Django configuration directory (settings.py, urls.py, wsgi.py)
├── static/               # Global static CSS, JS, and image assets
├── templates/            # HTML base and component templates (Bootstrap-based views)
├── db.sqlite3            # SQLite database file (ignored in production)
├── manage.py             # Django project manager script
├── requirements.txt      # Project library dependencies list
└── README_image.png      # README banner illustration
```

---

*Last updated: 10th August 2026 (Documentation and final codebase verification)*
