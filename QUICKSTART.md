# 🚀 Quick Start Guide

## Prerequisites

Before you begin, ensure you have:
- **Node.js** (v16 or higher) - [Download](https://nodejs.org/)
- **npm** (comes with Node.js)

## Installation Steps

### 1. Install Dependencies

Open your terminal in the project directory and run:

```bash
npm install
```

This will install all required packages including:
- Angular 17
- Ionic 7
- Chart.js
- Ionicons

### 2. Install Ionic CLI (if not already installed)

```bash
npm install -g @ionic/cli
```

## Running the Application

### Option 1: Using Ionic CLI (Recommended)

```bash
ionic serve
```

### Option 2: Using npm

```bash
npm start
```

The application will automatically open in your browser at `http://localhost:8100`

## First Time Setup

1. **Register a New Account**
   - Open the app in your browser
   - Click "Register Now"
   - Enter email: `demo@example.com`
   - Enter password: `demo123`
   - Confirm password: `demo123`
   - Click "Create Account"

2. **Login**
   - You'll be redirected to the login page
   - Enter your credentials
   - Click "Login"

3. **Create Your First Entry**
   - Click the floating "+" button
   - Select your mood
   - Write your journal entry
   - Click "Save Entry"

4. **Explore Features**
   - View all entries on the home page
   - Filter by mood using the chips
   - Search entries by content
   - Click an entry to view/edit/delete
   - Open the menu (top right) to access Analytics

## Testing the App

### Test User Creation
Try registering multiple users with different emails:
- `user1@test.com`
- `user2@test.com`

### Test Journal Entries
Create entries with different moods to see the analytics chart populate.

### Test Filtering
- Type in the search bar to filter by content
- Click mood chips to filter by specific moods
- Try combining search with mood filters

## Building for Production

To create a production build:

```bash
ionic build --prod
```

The built files will be in the `www/` directory.

## Troubleshooting

### Port Already in Use

If port 8100 is already taken:

```bash
ionic serve --port 8101
```

### Dependencies Not Installing

Clear cache and reinstall:

```bash
rm -rf node_modules package-lock.json
npm cache clean --force
npm install
```

### Chart Not Displaying

Ensure Chart.js is properly installed:

```bash
npm install chart.js
```

### Browser Issues

Try opening in a different browser or in incognito mode:
- Chrome (Recommended)
- Firefox
- Edge
- Safari

## Common Commands

```bash
# Start development server
ionic serve

# Build for production
ionic build --prod

# Check Ionic info
ionic info

# Generate new page
ionic generate page pageName

# Generate new service
ionic generate service serviceName
```

## Project Features to Demonstrate

When presenting this project, highlight:

1. **Authentication System** - Register/Login with validation
2. **CRUD Operations** - Create, Read, Update, Delete entries
3. **Data Persistence** - LocalStorage implementation
4. **Filtering & Search** - Real-time filtering
5. **Data Visualization** - Chart.js analytics
6. **Responsive Design** - Works on all devices
7. **Animations** - Smooth transitions
8. **Modern UI/UX** - Material Design principles

## Next Steps

After getting the app running:

1. Customize the color theme in `src/theme/variables.scss`
2. Add more mood options in the mood arrays
3. Enhance analytics with date range filters
4. Add export functionality for entries
5. Implement dark mode toggle
6. Add profile page with user settings

## Support

If you encounter any issues:

1. Check the console for errors (F12 in browser)
2. Verify all dependencies are installed
3. Ensure Node.js version is compatible
4. Check the README.md for more details

## Demo Data

For quick testing, you can use:

**Email**: `test@journal.com`
**Password**: `test1234`

(You'll need to register this account first)

## Video Demo Script

For recording a demo:

1. Show registration process
2. Login with new account
3. Create 3-4 entries with different moods
4. Demonstrate search functionality
5. Show mood filtering
6. View and edit an entry
7. Navigate to analytics page
8. Show the mood distribution chart
9. Demonstrate responsive design (resize browser)
10. Show logout functionality

---

🎉 **You're all set!** Enjoy using the Daily Journal App!

