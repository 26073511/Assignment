Bright Future Technologies Product Management System

A Java console-based product management system developed for Bright Future Technologies.

The application allows users to capture, search, update, delete, and generate reports for products stored in memory.

Features

* Capture new products
* Prevent duplicate product codes
* Search for products using a product code
* Update product warranty
* Update product price
* Update stock levels
* Delete products with confirmation
* Generate a product report
* Calculate total product value
* Calculate average product value
* Validate user input
* Exit the application

Product Information

Each product contains the following information:

* Product Code
* Product Name
* Warranty Period
* Product Category
* Price
* Stock Level
* Supplier

Product Categories

1. Desktop Computer
2. Laptop
3. Tablet
4. Printer
5. Gaming Console

Technologies Used

* Java
* Maven
* Java Scanner for user input
* Object-Oriented Programming
* Arrays for in-memory data storage

Project Structure

Assignment/
│
├── src/
│   └── main/
│       └── java/
│           └── com/
│               └── mycompany/
│                   └── main/
│                       ├── Main.java
│                       ├── Products.java
│                       └── ReportData.java
│
├── pom.xml
└── README.md

Requirements

Before running the application, make sure you have:

* JDK 25 or later
* Apache Maven

The project is configured to use Java 25.

Running the Application

1. Clone the Repository

git clone https://github.com/26073511/Assignment.git

2. Navigate to the Project

cd Assignment

3. Compile the Project

mvn clean compile

4. Run the Application

Run Main.java from your Java IDE.

Application Menu

When the application starts, the user can enter 1 to launch the menu.

Please select one of the following menu items:
(1) Capture a new product.
(2) Search for a product.
(3) Update a product.
(4) Delete a product.
(5) Print report.
(6) Exit Application.

Product Storage

Products are stored in an in-memory array with a maximum capacity of 10 products.

The ReportData class represents the product information, while the Products class contains the operations used to manage the products.

Because the application uses in-memory storage, all product data is lost when the application is closed.

Product Report

The product report displays the information for each stored product and calculates:

Total Product Count

The total number of products currently stored.

Total Product Value

Product Value = Product Price × Stock Level

The total product value is calculated by adding the value of all products.

Average Product Value

Average Product Value = Total Product Value ÷ Total Product Count

Author

Mashele Rifumo

Student Number: 26073511
