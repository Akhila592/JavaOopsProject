# Restaurant POS System - Java OOP Project

A comprehensive Point of Sale (POS) system for restaurants built using Java Object-Oriented Programming concepts. This project demonstrates various OOP principles including inheritance, polymorphism, interfaces, exception handling, and file I/O operations.

## 🍽️ Features

### Core Functionality
- **User Authentication**: Secure login system with username/password
- **Menu Management**: View and filter food items by type (Veg/Non-Veg) and price range
- **Order Management**: Add, remove, and edit items in orders
- **Inventory Tracking**: Real-time stock management with quantity validation
- **Bill Generation**: Automatic bill calculation with tax and discount support
- **File I/O**: Bill generation and storage in text files

### OOP Concepts Demonstrated
- **Inheritance**: `FoodItem` abstract class with `VegItem` and `NonVegItem` subclasses
- **Polymorphism**: Different food types with common interface
- **Interfaces**: `Orderable` and `Billable` interfaces for order and billing operations
- **Exception Handling**: Custom `InvalidOrderException` for error management
- **Encapsulation**: Private fields with public getter/setter methods
- **Abstraction**: Abstract classes and interface implementations

## 📁 Project Structure

```
JavaOopsProject/
├── javaProject/
│   └── javaProject/
│       └── src/
│           ├── Main.java                 # Main application entry point
│           ├── data/
│           │   └── bills.txt             # Generated bill files
│           ├── exceptions/
│           │   ├── InvalidOrderException.java
│           │   └── InvalidOrderException.class
│           ├── interfaces/
│           │   ├── Billable.java         # Interface for billing operations
│           │   ├── Billable.class
│           │   ├── Orderable.java        # Interface for order operations
│           │   └── Orderable.class
│           ├── menu/
│           │   ├── FoodItem.java         # Abstract base class for food items
│           │   ├── FoodItem.class
│           │   ├── VegItem.java          # Vegetarian food items
│           │   ├── VegItem.class
│           │   ├── NonVegItem.java       # Non-vegetarian food items
│           │   └── NonVegItem.class
│           └── order/
│               ├── Bill.java             # Bill generation and calculation
│               ├── Bill.class
│               ├── Order.java            # Order management
│               └── Order.class
```


### Login Credentials
- **Username:** `admin`
- **Password:** `password`

## 🎯 Usage Guide

### Main Menu Options
1. **View Menu** - Display all available food items with prices and stock
2. **Add to Order** - Add items to your current order
3. **Remove Item from Order** - Remove items and restore stock
4. **View Current Order** - See order summary with totals
5. **Filter Menu** - Filter by Veg/Non-Veg or price range
6. **Edit Order Quantity** - Modify quantities of ordered items
7. **Generate Bill & Exit** - Calculate final bill with tax/discount
8. **Exit** - Exit without generating bill

### Sample Menu Items
- **Veg Items:**
  - Paneer Butter Masala - ₹180
  - Veg Burger - ₹100
- **Non-Veg Items:**
  - Chicken Biryani - ₹250

### Bill Features
- **Subtotal Calculation** - Sum of all ordered items
- **Discount Support** - Percentage-based discounts (0-100%)
- **Tax Calculation** - 5% tax on discounted amount
- **File Generation** - Bills saved to `data/bills.txt`


## 🛠️ Development Features

### Code Quality
- **Clean Code Principles** - Well-structured and readable code
- **SOLID Principles** - Single responsibility, open/closed, etc.
- **Exception Handling** - Comprehensive error management
- **Input Validation** - Robust user input validation

### Extensibility
- Easy to add new food item types
- Modular design for adding new features
- Interface-based design for flexibility
- Configurable tax and discount rates


## 🤝 Contributing

This is a learning project demonstrating Java OOP concepts. Feel free to:
- Fork the repository
- Add new features
- Improve existing functionality
- Report bugs or issues
- Suggest enhancements

## 📄 License

This project is created for educational purposes to demonstrate Java Object-Oriented Programming concepts.

