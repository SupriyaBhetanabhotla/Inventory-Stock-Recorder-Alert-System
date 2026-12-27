Inventory Stock & Reorder Alert System

Project Description

The Inventory Stock & Reorder Alert System is a menu-driven application developed using C programming language.

This project helps store managers manage inventory, track stock quantities, sell products, restock items and generate reorder alerts when stock levels are low.

It also calculates the total inventory value and prevents duplicate item IDs and excessive sales.

Features

- Add new inventory items.
- Display all available items.
- Search items by ID or name.
- Sell items and update stock.
- Restock existing items.
- Generate reorder alert reports.
- Calculate total inventory value.
- Prevent duplicate item IDs.
- Prevent selling more than the available stock.

Technologies Used

- Programming Language: C
- Compiler: GCC
- IDE: VS Code / Code::Blocks
- Header Files: "stdio.h", "string.h"

C Concepts Used

- Structures
- Arrays
- User-defined functions
- Conditional statements
- Switch statements
- For loops
- Do-while loops
- String handling

Project Structure

Inventory-Stock-System/
│
├── inventory.c
└── README.md

How to Compile and Run

Step 1: Install GCC

Make sure GCC is installed on your system.

Step 2: Download the Project

Download or clone this repository to your computer.

Step 3: Compile the Program

Open the terminal in the project folder and enter:

gcc inventory.c -o inventory

Step 4: Run the Program

For Windows:

.\inventory.exe

For Linux or macOS:

./inventory

Menu Options

============================
 INVENTORY STOCK SYSTEM
============================
1. Add Item
2. Display Items
3. Sell Item
4. Restock Item
5. Reorder Alert Report
6. Total Inventory Value
7. Exit

Sample Input and Output

1. Adding an Item

Input:

Enter your choice: 1
Enter Item ID: 101
Enter Item Name: Pen
Enter Category: Stationery
Enter Stock Quantity: 10
Enter Reorder Level: 15
Enter Price: 20

Output:

Item added successfully!

2. Displaying Items

Input:

Enter your choice: 2

Output:

--- Inventory Details ---

Item ID: 101
Name: Pen
Category: Stationery
Stock: 10
Reorder Level: 15
Price: 20.00

3. Selling an Item

Input:

Enter your choice: 3
1. Search by ID
2. Search by Name
Enter choice: 1
Enter Item ID: 101
Available Stock: 10
Enter Quantity to Sell: 5

Output:

Item sold successfully!

4. Restocking an Item

Input:

Enter your choice: 4
1. Search by ID
2. Search by Name
Enter choice: 1
Enter Item ID: 101
Enter Restock Quantity: 20

Output:

Stock updated successfully!
Current Stock: 25

5. Reorder Alert Report

Input:

Enter your choice: 5

Output:

No items need reordering.

If the stock is below or equal to the reorder level, the system generates a reorder alert.

Example:

--- Reorder Alert Report ---

Item ID: 101
Name: Pen
Current Stock: 10
Suggested Restock: 20

6. Total Inventory Value

Input:

Enter your choice: 6

Output:

Total Inventory Value: 500.00

7. Exit

Input:

Enter your choice: 7

Output:

Thank you!

Formulas Used

Suggested Restock Quantity:

Suggested Restock = (Reorder Level × 2) - Current Stock

Total Inventory Value:

Total Value = Sum of (Stock × Price) of all items

Advantages

- Easy to understand and operate.
- Reduces manual inventory management.
- Helps identify low-stock products.
- Prevents duplicate item IDs.
- Provides accurate inventory valuation.
- Helps store managers plan restocking.

Conclusion

The Inventory Stock & Reorder Alert System is a simple and efficient C project that automates basic inventory management. It demonstrates the practical implementation of structures, arrays, functions and conditional statements in C programming.

Author

Name: Supriya Bhetanabhotla

Roll Number: 26011CSECS0050

Project: Inventory Stock & Recorder Alert System
