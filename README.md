# 🛒 TechStore – Automated Testing Report

## 📌 Project Overview
**TechStore** is a PHP/MySQL-based e-commerce web application.

This repository contains the **automated functional testing** performed using **Selenium WebDriver (Python)**.

The main objective of this testing was to validate:
- User Authentication (Registration & Login)
- Admin Functionalities
- Cart Operations

---

## 🧪 Test Summary

| Metric        | Value |
|--------------|------|
| Total Tests  | 11   |
| Passed       | 11   |
| Failed       | 0    |
| Pass Rate    | ✅ 100% |

✔ All test cases passed successfully  
✔ No defects were found  

---

## ⚙️ Tech Stack

- **Backend:** PHP, MySQL  
- **Testing Framework:** Selenium WebDriver  
- **Language:** Python  
- **Environment:** Localhost (XAMPP/WAMP)  
- **Browser:** Google Chrome  

---

## 🧩 Modules Tested

### 🔐 Authentication
- Registration with valid data  
- Registration with duplicate email  
- Login with valid credentials  
- Login with invalid credentials  

### 🛠 Admin Panel
- Navigate to Add Product page  
- Navigate to Total Users page  

### 🛒 Cart System
- Add product to cart  
- Open cart via header  
- Empty cart validation  
- Cart display with products  

---

## 📂 Test Cases Implemented

- FR-1: Registration with Valid Information  
- FR-2: Registration with Existing Email  
- FR-3: Login with Valid Credentials  
- FR-4: Login with Wrong Password  
- FR-5: Login with Invalid Credentials  
- FR-6: Admin – Navigate to Add Product Page  
- FR-7: Admin – Navigate to Total Users Page  
- FR-8: Add Product to Cart  
- FR-9: Open Cart via Header  
- FR-10: Empty Cart Validation  
- FR-11: Cart Display with Products  

---

## 🚀 How to Run the Tests

### 🔧 Prerequisites

Install required tools:

```bash
python --version
pip install selenium webdriver-manager
```

---

### 🌐 Setup Application

1. Install XAMPP or WAMP  
2. Place the project inside `htdocs`  
3. Start Apache & MySQL  
4. Open in browser:

```bash
http://localhost/TechStore/Controller/
```

---

### ▶ Run Test Scripts

```bash
python test_registration.py
python test_login.py
python test_admin.py
python test_cart.py
```

✔ ChromeDriver will be automatically managed  
✔ Browser will open and execute tests  

---

## 📸 Sample Test Flow

### ✅ Registration Test
- Enter valid user information  
- Upload profile image  
- Verify successful registration  

### ✅ Login Test
- Enter valid credentials  
- Verify redirection to home page  

### ✅ Cart Test
- Add product to cart  
- Open cart  
- Verify product display  

---

## 📊 Testing Features

- Automated UI Testing  
- Explicit Wait Implementation  
- Real Browser Execution  
- Error Handling & Logging  
- Form Validation Testing  

---

## 📁 Project Structure

```bash
TechStore-Testing/
│
├── tests/
│   ├── test_registration.py
│   ├── test_login.py
│   ├── test_admin.py
│   └── test_cart.py
│
├── reports/
│   └── TechStore_Test_Report.pdf
│
├── README.md
└── requirements.txt
```

---

## 🧾 Conclusion

All modules of the TechStore application performed correctly:

✔ Authentication system works properly  
✔ Admin navigation is functional  
✔ Cart system behaves as expected  

🎯 **Final Verdict:**  
The system is **functionally stable and fully tested**.

---

## 👨‍💻 Author

**Aymanur Rahman**  
CSE Student, AIUB  
📧 aymanrahman375@gmail.com  
🔗 GitHub: https://github.com/Aymanpg  

---

## ⭐ Support

If you find this project helpful, please give it a ⭐ on GitHub!
