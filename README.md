
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:141E30,50:243B55,100:6C63FF&height=230&section=header&text=Grocery%20Shop%20Management%20System&fontSize=36&fontColor=ffffff&animation=fadeIn&fontAlignY=35&desc=Billing%20%7C%20Inventory%20%7C%20Expiry%20Control&descSize=17&descAlignY=58" width="100%"/>

<br>

# 🛒 Grocery Shop Management System

### Designed Using Oracle SQL, PL/SQL & APEX

<br>

<img src="https://img.shields.io/badge/👥%20Team%20Member-S.M.%20Tanzim%20Hassan-243B55?style=for-the-badge">
<br>
<img src="https://img.shields.io/badge/👥%20Team%20Member-Sharmin%20Jahan%20Nijhum-243B55?style=for-the-badge">
<br>
<img src="https://img.shields.io/badge/👥%20Team%20Member-Nur%20Mohammad%20Mahi-243B55?style=for-the-badge">

<br><br>

<img src="https://img.shields.io/badge/🎓%20Faculty-Khairum%20Islam%20Seme-6C63FF?style=for-the-badge">

<br><br>

<img src="https://img.shields.io/badge/🗄️%20Database-Oracle%2012c+-F80000?style=for-the-badge">
<img src="https://img.shields.io/badge/⚙️%20PL%2FSQL-6C63FF?style=for-the-badge">
<img src="https://img.shields.io/badge/🌐%20Oracle%20APEX-243B55?style=for-the-badge">

</div>

---

## 🛒 About the Project

The **Grocery Shop Management System** is an **Oracle database project** that manages the products, suppliers, customers, billing and inventory of a grocery shop.

Stock is updated automatically by **triggers**, bills are created by a **stored procedure**, and the sale of expired products is **blocked by the database**.

**📦 Purchase → 🏷️ Stock → 🧾 Bill → 💳 Payment**

---

## 🎯 Project Objectives

- 🗂️ Design a relational database normalized up to **3NF**
- 📦 Keep inventory correct after every purchase and sale
- 🚫 Block the sale of expired products
- 🧾 Generate customer bills with payment
- 📊 Produce useful business reports

---

## ✨ Features

| Feature | Description |
| --- | --- |
| 🧾 **Generate Bill** | Creates the sale, its items and the payment |
| 🚫 **Expiry Check** | Expired products cannot be sold |
| 📦 **Auto Stock Update** | Purchases add stock, sales reduce it |
| ⚠️ **No Overselling** | A sale fails if stock is not enough |
| 👤 **Add Customer** | An existing phone number returns the old ID |
| ⏳ **Expiring Soon** | Perishable products expiring within 7 days |
| 📊 **Sales by Category** | Total sales for every category |
| 🏆 **Top Supplier & Loyal Customer** | Best supplier and most frequent buyer |

---

## 🧩 ER Diagram

<div align="center">
<img src="er_diagram.png" alt="ER Diagram" width="90%">
</div>

---

## 🗄️ Database Tables

| Table | Stores |
| --- | --- |
| `CATEGORY` | Product groups and perishable flag |
| `PRODUCT` | Price, stock and expiry date |
| `SUPPLIER` | Supplier details |
| `PURCHASE` | Purchases from suppliers |
| `PURCHASE_ITEM` | Products in each purchase |
| `CUSTOMER` | Customer details |
| `SALE` | Customer bills |
| `SALE_ITEM` | Products in each bill |
| `PAYMENT` | Amount and method (Cash, Card, UPI) |

---

## ⚙️ Triggers & Procedures

| Name | Type | Work |
| --- | --- | --- |
| `trg_no_expired_sale` | Trigger | Blocks expired product sales |
| `trg_purchase_stock` | Trigger | Adds stock on purchase |
| `trg_sale_stock` | Trigger | Reduces stock on sale |
| `generate_bill` | Procedure | Creates and prints a bill |
| `add_customer` | Procedure | Adds a new customer |

### 🧾 Billing Workflow

```text
Select Customer & Products
          │
          ▼
   Check Expiry ──── Expired ────► ❌ Bill Cancelled
          │
          ▼
   Check Stock ───── Not Enough ─► ❌ Bill Cancelled
          │
          ▼
Reduce Stock → Save Payment → 🧾 Print Bill
```

---

## 🖥️ APEX App Screenshots

### 🧾 Customer Bills

<img src="screenshots/1_customer_bill_bd.png" alt="Customer bills" width="100%">

### 🚫 Expired Product Blocked

<img src="screenshots/2_expired_product_error.png" alt="Expired product error" width="70%">

### ⏳ Expiring Soon

<img src="screenshots/3_expiring_soon.png" alt="Expiring soon" width="100%">

### 📊 Sales by Category

<img src="screenshots/4_sales_by_category.png" alt="Sales by category" width="100%">

### 🚚 Top Supplier

<img src="screenshots/5_top_supplier.png" alt="Top supplier" width="100%">

### 🏆 Loyal Customer

<img src="screenshots/6_loyal_customer_bd.png" alt="Loyal customer" width="100%">

---

## 📁 Project Structure

```text
Grocery-Shop-Management-System/
│
├── 📂 screenshots/
│   ├── 1_customer_bill_bd.png
│   ├── 2_expired_product_error.png
│   ├── 3_expiring_soon.png
│   ├── 4_sales_by_category.png
│   ├── 5_top_supplier.png
│   └── 6_loyal_customer_bd.png
│
├── 📄 grocery_shop_bd.sql
├── 📄 apex_setup_bd.sql
├── 📄 bill_extras_bd.sql
├── 🖼️ er_diagram.png
└── 📄 README.md
```

---

## 🚀 Getting Started

> ⚠️ The setup scripts drop existing tables with the same names.

### SQL*Plus

```sql
@grocery_shop_bd.sql
```

In **SQL Developer**, open the file and press **F5**.

### Oracle APEX

1. Go to **SQL Workshop → SQL Scripts → Upload**
2. Run `apex_setup_bd.sql`
3. Run `bill_extras_bd.sql`

### Try a Bill

```sql
SET SERVEROUTPUT ON

DECLARE
    v_sale sale.sale_id%TYPE;
BEGIN
    generate_bill(
        4,
        SYS.ODCINUMBERLIST(1, 4, 14),
        SYS.ODCINUMBERLIST(2, 1, 1),
        'UPI',
        v_sale
    );
END;
/
```

---

## 🔮 Future Improvements

- 📅 Batch-wise expiry date tracking
- 🛍️ Any number of products per bill in the APEX app
- 🔔 Low stock alerts
- 💰 Profit reports

---

## 🎓 Learning Outcomes

- ER modelling and normalization
- Constraints, joins and grouping
- Triggers and stored procedures
- Building an app with Oracle APEX

---

<div align="center">

## ⭐ Thanks for Exploring Our Project!

### 🛒 Grocery Shop Management System

**Smart Inventory • Secure Billing • Better Management**

<br>

### 💻 BUILDING IDEAS INTO REALITY

**Learn • Build • Innovate • Grow 🚀**

<br>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:6C63FF,50:243B55,100:141E30&height=170&section=footer&text=CODE%20%7C%20CREATE%20%7C%20INNOVATE&fontSize=28&fontColor=ffffff&animation=fadeIn&fontAlignY=65" width="100%"/>

</div>
