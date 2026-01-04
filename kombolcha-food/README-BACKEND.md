KochaEats Backend Server

 Quick Start

 Option 1: Use the Batch File (Windows)
1. Double-click `start-backend.bat`
2. Wait for "Server running on port 3000" message
3. Keep the terminal window open

 Option 2: Manual Start
1. Open terminal/command prompt
2. Navigate to the `backend` folder:
   
   cd kochaEats2/backend
   
3. Install dependencies (first time only):
   
   npm install
   
4. Start the server:
   
   npm start
   

What happens when backend is running:
- ✅ Registration and login work with database
- ✅ User data is saved permanently
- ✅ Orders are stored in database

What happens when backend is NOT running:
- ⚠️ App works in "offline mode"
- ⚠️ Registration/login work locally (browser storage)
- ⚠️ Data is not permanently saved
 Server Details:
- URL: http://localhost:3000
- Database: MySQL (auto-created)
- Tables: users, riders, admins, orders

Troubleshooting:
1. Make sure MySQL is installed (or app will use offline mode)
2. Make sure port 3000 is not in use
3. Check console for error messages