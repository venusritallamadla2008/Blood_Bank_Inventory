# Blood Bank Inventory Management System

A simple web-based Blood Bank Inventory Management System built using HTML, CSS, and JavaScript.

## About the Project

This project helps manage blood stock records in a simple and organized way. Users can add blood inventory details, check available stock, search records, and monitor expiry dates.

## Features

- Add blood stock records.
- Select blood groups and blood components.
- Enter quantity, collection date, and expiry date.
- View total blood units and stock records.
- Identify low-stock records.
- Get alerts for expired or soon-to-expire stock.
- Search inventory by blood group or component.
- Delete existing stock records.
- Store data using browser Local Storage.

## Technologies Used

- HTML
- CSS
- JavaScript

## Project Structure

```text
Blood_Bank_Inventory/
│
├── index.html
├── style.css
├── script.js
└── README.md
```

## How to Run

1. Download or clone this repository.
2. Open the project folder.
3. Open `index.html` in any web browser.
4. Start adding and managing blood stock records.

## Inventory Rules

- Low stock: Fewer than 5 units in a record.
- Expiry alert: Stock that has expired or will expire within 7 days.

## Data Storage

The project uses browser Local Storage to save inventory records. Data is stored locally in the browser and is not shared between devices.

## Disclaimer

This project is developed for educational purposes as a student project. It is a demonstration and is not intended for actual hospital or clinical use.
