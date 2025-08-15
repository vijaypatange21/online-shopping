# 🛍️ ShopSaga – Full-Stack E-commerce Platform

ShopSaga is a complete e-commerce web application built with **Django** and **Bootstrap 5**, offering a seamless, modern shopping experience with secure authentication, dynamic cart updates, and a mobile-first responsive design.

---

## 🚀 Features

- **User Authentication** – Registration, login, profile management  
- **Shopping Cart** – Real-time AJAX updates  
- **Product Search & Browsing** – Fast and intuitive navigation  
- **Secure Checkout** – CSRF protection & input validation  
- **Order Tracking** – Stay updated on purchase status  
- **Customer Reviews** – Collect and display user feedback  
- **Responsive Design** – Mobile-first & cross-browser compatible  
- **Currency Support** – Indian Rupee (₹) integrated  

---

## 🛠 Tech Stack

- **Backend:** Django, Python, SQLite  
- **Frontend:** HTML5, CSS3, JavaScript, Bootstrap 5  
- **APIs:** RESTful APIs for communication  
- **Security:** Environment variables, secure authentication, validation  

---

## 📦 Installation

```bash
# Clone repository
git clone https://github.com/vijaypatange21/online-shopping.git
cd online-shopping

# Create virtual environment
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Run migrations
python manage.py migrate

# Start development server
python manage.py runserver
