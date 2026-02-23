# 🍔 LPU Smart AI-Enabled Food Stall Management System

## 📌 Project Overview

This project is a Flask-based Smart Campus Food Management System developed for Lovely Professional University (LPU).

The system allows students to pre-order food, select preferred break time slots, and reduce congestion at campus food stalls using real-time demand tracking and slot-based optimization.

---

## 🎯 Objective

To design and implement a smart web-based solution that:

- Reduces waiting time at food stalls
- Tracks food demand in real-time
- Displays peak order slots
- Recommends least crowded break slots
- Improves campus food service efficiency

---

## 👩‍🎓 Student Features

- User Registration & Login
- Browse Cafeteria Menu
- Add Items to Cart
- Select Preferred Time Slot
- AI-Based Least Crowded Slot Recommendation
- Real-Time Slot Demand Display
- Order Tracking

---

## 👨‍🍳 Admin Features

- Admin Dashboard
- Manage Menu Items
- Toggle Item Availability
- Monitor Peak Time Slots
- Update Order Status
- Demand Analytics Overview

---

## 🛠 Technologies Used

- Python (Flask Framework)
- SQLite Database
- HTML5
- Bootstrap 5
- Jinja2 Templating Engine

---

## 🧠 System Working

1. Students place food orders.
2. Orders are stored in SQLite database.
3. The system groups orders by time slot.
4. Slot capacity percentage is calculated dynamically.
5. Slots are categorized as:
   - Low Congestion
   - Moderate
   - Peak
6. The system recommends the least crowded slot.

---

## 🤖 AI-Based Logic

Although a full machine learning model is not implemented, the system uses demand-based optimization logic to recommend the least congested break slot.

Future versions can integrate:

- Predictive analytics
- Time-series demand forecasting
- ML-based crowd prediction

---

## 🗄 Database

The database schema is defined in:

schema.sql

It includes tables for:

- Users
- Menu Items
- Orders
- Time Slots

---

## ▶ How to Run the Project

### 1️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

### 2️⃣ Run the Application

```bash
python app.py
```

### 3️⃣ Open in Browser

```
http://127.0.0.1:5000/
```

---

## 📹 Project Explanation Includes

- Theoretical background of congestion management
- Flask routing and backend logic
- Database integration
- Slot optimization logic
- Challenges faced during development

---

## 🚀 Future Improvements

- Payment Gateway Integration
- QR Code-Based Pickup
- Mobile App Version
- Machine Learning Demand Prediction
- SMS/Email Notifications

---

## 📚 Academic Note

This project was developed as part of Project II for the course:

Python and Full Stack  
Lovely Professional University

---

## 👨‍💻 Developer

## 👨‍🎓 Author
**Om Pandey**  
Computer Science Student  
Lovely Professional University, Punjab