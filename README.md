# Expense Tracker - MERN Stack

A simple and functional Expense Tracker web application to manage daily expenses, track total spending, filter by category, and store data.

## Problem Solved
People lose track of daily small expenses. This app helps to add, view, delete and filter expenses easily in one place.

## Features
- Add Expense with Title, Amount, Category, Date
- Delete Expense
- Category Filter - Food, Transport, Shopping, Bills, Others
- Total Balance / Total Spent Calculation
- Data Saved in LocalStorage (Frontend Demo) + MongoDB (Backend)
- Responsive Pink UI - Mobile Friendly

## Technologies Used
- MongoDB - Database
- Express.js - Backend Framework
- React.js - Frontend (Structure) / HTML, CSS, JS for Live Demo
- Node.js - Backend Runtime
- GitHub Pages - Deployment

## Application Architecture
- Frontend: `index.html` - UI, Form, Expense List
- Backend: `server.js` - Express APIs - GET /api/expenses, POST /api/expenses, DELETE /api/expenses/:id
- Database: MongoDB - expenses collection - title, amount, category, date
- Flow: User -> Frontend -> Express API -> MongoDB

## Setup and Installation
1. Clone Repo: git clone https://github.com/daraspoorthi-del/expense-tracker-mern.git
2. Backend: cd expense-tracker-mern, npm install, npm start
3. Frontend: Open index.html OR Live Demo link
4. MongoDB: Create local / Atlas DB, add MONGO_URI in .env

## How to Run
- Backend: `node server.js` - Runs on http://localhost:5000
- Frontend: Open https://daraspoorthi-del.github.io/expense-tracker-mern/

## Screenshots
Live Demo: https://daraspoorthi-del.github.io/expense-tracker-mern/

## AI Development Experience - Code0 Usage
I used Code0 VS Code Extension for development:

1. **Repo Understanding:** Asked Code0 to explain repo structure. Verified via File Explorer. Helped to plan files.
2. **Component Development:** Asked Code0 to create Expense Form UI. Verified code in index.html and tested Add Expense.
3. **API Creation:** Asked Code0 to create Express APIs for expenses. Verified routes in server.js via testing.
4. **Debugging:** When file was not created / folder empty, used Code0 to re-check. Independently verified via Ctrl+S and GitHub upload.
5. **Refactoring:** Asked Code0 to improve UI and add Category Filter. Verified filter working in live demo.

## Known Limitations
- Live Demo uses LocalStorage, Backend needs local MongoDB setup.
- React build not deployed, HTML demo deployed for quick review.

## Author
Spoorthi Gopal
