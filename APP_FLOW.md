# 🔄 Daily Journal App - Application Flow

## Visual Flow Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                      START APPLICATION                       │
└──────────────────────┬──────────────────────────────────────┘
                       │
                       ▼
        ┌──────────────────────────┐
        │    LOGIN PAGE (/)        │
        │  • Email Input           │
        │  • Password Input        │
        │  • Login Button          │
        │  • Register Link         │
        └──────┬──────────┬────────┘
               │          │
        No User│          │Has Account
               │          │
               ▼          ▼
    ┌──────────────┐   ┌──────────┐
    │ REGISTER     │   │  LOGIN   │
    │ PAGE         │   │  SUCCESS │
    │              │   └─────┬────┘
    │ • Email      │         │
    │ • Password   │         │
    │ • Confirm    │         ▼
    │ • Submit     │   ┌─────────────────────┐
    └──────┬───────┘   │   HOME PAGE         │◄────┐
           │           │   (/home)           │     │
           │           │                     │     │
           │           │  • Today's Date     │     │
           │           │  • Entry Cards      │     │
    Success│           │  • Search Bar       │     │
           │           │  • Mood Filters     │     │
           │           │  • FAB Button (+)   │     │
           └──────────►│  • Side Menu        │     │
                       └─┬─────┬─────┬───────┘     │
                         │     │     │             │
              ┌──────────┘     │     └───────┐     │
              │                │             │     │
              ▼                ▼             ▼     │
    ┌──────────────────┐  ┌────────────┐  ┌───────────────┐
    │  NEW ENTRY       │  │ VIEW/EDIT  │  │  ANALYTICS    │
    │  (/new-entry)    │  │ ENTRY      │  │  (/analytics) │
    │                  │  │ (/view/id) │  │               │
    │  • Mood Selector │  │            │  │  • Chart      │
    │  • Text Area     │  │ • Content  │  │  • Stats      │
    │  • Date/Time     │  │ • Edit Btn │  │  • Breakdown  │
    │  • Save Button   │  │ • Delete   │  │               │
    │  • Cancel        │  │ • Back     │  │               │
    └────────┬─────────┘  └──────┬─────┘  └───────┬───────┘
             │                   │                │
      Save   │            Update │         View   │
             │                   │                │
             └───────────────────┴────────────────┘
                                 │
                                 │
                          Return to Home
```

---

## 📱 Page-by-Page Breakdown

### 1. **Login Page** (`/login`)

**Route Guard**: `loginGuard` (redirects to home if logged in)

**Layout**:
```
┌────────────────────────────┐
│     [Book Icon]            │
│   Daily Journal            │
│ Your personal space...     │
│                            │
│  ┌──────────────────────┐  │
│  │  Welcome Back        │  │
│  │                      │  │
│  │  📧 Email            │  │
│  │  🔒 Password         │  │
│  │                      │  │
│  │  [Login Button]      │  │
│  │                      │  │
│  │  Don't have account? │  │
│  │  [Register Now]      │  │
│  └──────────────────────┘  │
└────────────────────────────┘
```

**Actions**:
- Validate email format
- Check credentials
- Show toast on error/success
- Navigate to home on success

---

### 2. **Register Page** (`/register`)

**Route Guard**: `loginGuard`

**Layout**:
```
┌────────────────────────────┐
│  [←] Create Account        │
├────────────────────────────┤
│     [Person Icon]          │
│   Join Daily Journal       │
│                            │
│  ┌──────────────────────┐  │
│  │  📧 Email            │  │
│  │  🔒 Password         │  │
│  │  🔒 Confirm Pass     │  │
│  │                      │  │
│  │  [Create Account]    │  │
│  └──────────────────────┘  │
└────────────────────────────┘
```

**Validations**:
- Email format check
- Password length (min 4)
- Passwords match
- Email not already registered

**Actions**:
- Save user to LocalStorage
- Show success toast
- Redirect to login

---

### 3. **Home Page** (`/home`)

**Route Guard**: `authGuard` (requires login)

**Layout**:
```
┌────────────────────────────┐
│ Your Daily Journal    [☰]  │
├────────────────────────────┤
│  📅 Thursday, Nov 6, 2025  │
│                            │
│  [🔍 Search entries...]    │
│                            │
│  [All] [😊] [😔] [😌]...   │
│                            │
│  ┌──────────────────────┐  │
│  │ 😊  Nov 6, 2025      │  │
│  │     10:30 AM         │  │
│  │                      │  │
│  │ Had a great day...   │  │
│  └──────────────────────┘  │
│                            │
│  ┌──────────────────────┐  │
│  │ 😔  Nov 5, 2025      │  │
│  │     09:15 PM         │  │
│  │                      │  │
│  │ Feeling a bit down.. │  │
│  └──────────────────────┘  │
│                            │
│                        [+] │
└────────────────────────────┘

Side Menu:
┌──────────────┐
│ 📊 Analytics │
│ 🚪 Logout    │
└──────────────┘
```

**Features**:
- Display all user entries
- Real-time search
- Mood filtering
- Click to view details
- Floating add button

---

### 4. **New Entry Page** (`/new-entry`)

**Route Guard**: `authGuard`

**Layout**:
```
┌────────────────────────────┐
│  [←] New Entry             │
├────────────────────────────┤
│  📅 2025-11-06 at 10:35 AM │
│                            │
│  ┌──────────────────────┐  │
│  │ 😊 How are you       │  │
│  │    feeling?          │  │
│  │                      │  │
│  │ [😊] [😔] [😌] [😃]  │  │
│  │ [😰] [😴] [😍] [😤]  │  │
│  └──────────────────────┘  │
│                            │
│  ┌──────────────────────┐  │
│  │ ✏️ What's on your    │  │
│  │    mind?             │  │
│  │                      │  │
│  │  [Text Area...]      │  │
│  │                      │  │
│  └──────────────────────┘  │
│                            │
│  [💾 Save Entry]           │
│  [✖️ Cancel]               │
└────────────────────────────┘
```

**Flow**:
1. Auto-capture current date/time
2. User selects mood
3. User writes content
4. Click Save → Validate → Store → Navigate to Home

---

### 5. **View/Edit Entry** (`/view-entry/:id`)

**Route Guard**: `authGuard`

**View Mode**:
```
┌────────────────────────────┐
│  [←] View Entry            │
├────────────────────────────┤
│  📅 Nov 6, 2025      😊    │
│      10:35 AM              │
│                            │
│  ┌──────────────────────┐  │
│  │                      │  │
│  │  Had a great day at  │  │
│  │  college! Learned    │  │
│  │  Ionic and built     │  │
│  │  this amazing app.   │  │
│  │                      │  │
│  └──────────────────────┘  │
│                            │
│  [✏️ Edit Entry]           │
│  [🗑️ Delete Entry]         │
└────────────────────────────┘
```

**Edit Mode**:
```
┌────────────────────────────┐
│  [←] Edit Entry            │
├────────────────────────────┤
│  📅 Nov 6, 2025            │
│      10:35 AM              │
│                            │
│  ┌──────────────────────┐  │
│  │ 😊 Change mood       │  │
│  │ [😊] [😔] [😌]...    │  │
│  └──────────────────────┘  │
│                            │
│  ┌──────────────────────┐  │
│  │  [Editable Text]     │  │
│  └──────────────────────┘  │
│                            │
│  [💾 Save Changes]         │
│  [✖️ Cancel]               │
└────────────────────────────┘
```

**Actions**:
- Toggle between view/edit modes
- Update entry in LocalStorage
- Delete with confirmation
- Navigate back to home

---

### 6. **Analytics Page** (`/analytics`)

**Route Guard**: `authGuard`

**Layout**:
```
┌────────────────────────────┐
│  [←] 📊 Analytics          │
├────────────────────────────┤
│  ┌──────┐    ┌──────────┐  │
│  │  15  │    │ 😊 Happy │  │
│  │Total │    │   Most   │  │
│  └──────┘    └──────────┘  │
│                            │
│  ┌──────────────────────┐  │
│  │ Mood Distribution    │  │
│  │                      │  │
│  │     [Doughnut]       │  │
│  │       Chart          │  │
│  │                      │  │
│  └──────────────────────┘  │
│                            │
│  ┌──────────────────────┐  │
│  │ Mood Breakdown       │  │
│  │                      │  │
│  │ 😊 Happy    [5] 33%  │  │
│  │ ███████░░░           │  │
│  │                      │  │
│  │ 😌 Calm     [4] 27%  │  │
│  │ ██████░░░░           │  │
│  │                      │  │
│  │ 😃 Excited  [3] 20%  │  │
│  │ █████░░░░░           │  │
│  └──────────────────────┘  │
└────────────────────────────┘
```

**Features**:
- Total entries count
- Most frequent mood
- Interactive doughnut chart
- Detailed breakdown with percentages
- Progress bars for each mood

---

## 🔄 Data Flow

### LocalStorage Structure

```javascript
{
  // All registered users
  "users": [
    {
      "email": "user@example.com",
      "password": "hashed_password"
    }
  ],
  
  // Currently logged in user
  "loggedInUser": "user@example.com",
  
  // All journal entries
  "entries": [
    {
      "id": "1699123456789-abc123",
      "email": "user@example.com",
      "content": "Today was amazing!",
      "date": "2025-11-06",
      "time": "10:35 AM",
      "mood": "😊",
      "timestamp": 1699123456789
    }
  ]
}
```

---

## 🎯 User Journey Examples

### Journey 1: New User Registration
```
Start → Login Page → Click "Register Now" 
→ Fill Registration Form → Submit 
→ Toast: "Registration Successful!" 
→ Redirect to Login → Login 
→ Home Page
```

### Journey 2: Creating First Entry
```
Home Page → Click FAB (+) 
→ New Entry Page → Select Mood 😊 
→ Write Content → Click "Save Entry" 
→ Toast: "Entry saved successfully!" 
→ Home Page (entry appears)
```

### Journey 3: Editing an Entry
```
Home Page → Click Entry Card 
→ View Entry Page → Click "Edit Entry" 
→ Edit Mode → Modify Content/Mood 
→ Click "Save Changes" 
→ Toast: "Entry updated successfully!" 
→ Back to View Mode
```

### Journey 4: Viewing Analytics
```
Home Page → Open Menu (☰) 
→ Click "Analytics" 
→ Analytics Page → View Chart & Stats 
→ Back to Home
```

### Journey 5: Filtering Entries
```
Home Page → Click Mood Chip 😊 
→ Entries filtered to show only happy entries 
→ Type in Search Bar 
→ Further filtered by search term
```

---

## 🔒 Authentication Flow

```
┌──────────────┐
│ App Starts   │
└──────┬───────┘
       │
       ▼
┌──────────────────┐
│ Check LocalStorage│
│ for loggedInUser │
└──────┬───────────┘
       │
       ├──────► User Found ──────► Home Page
       │
       └──────► No User ───────► Login Page
```

---

## 🎨 Animation Sequence

### Page Load Animations
```
Login Page:
  Logo      : fadeInDown (0s)
  Card      : slideUp (0.2s)

Home Page:
  Header    : slideDown (0s)
  Search    : fadeIn (0.2s)
  Entry 1   : slideIn (0s delay)
  Entry 2   : slideIn (0.1s delay)
  Entry 3   : slideIn (0.2s delay)
  
Analytics:
  Stats     : fadeInUp (0s)
  Chart     : fadeIn (0.3s)
  Breakdown : slideInRight (0.5s)
```

---

## 📊 State Management

```
StorageService (Single Source of Truth)
    │
    ├──► Users Management
    │     ├─ addUser()
    │     ├─ authenticateUser()
    │     └─ getLoggedInUser()
    │
    ├──► Entry Management
    │     ├─ addEntry()
    │     ├─ getEntries()
    │     ├─ updateEntry()
    │     └─ deleteEntry()
    │
    └──► Analytics
          ├─ getMoodStats()
          └─ getMoodsByDateRange()
```

---

## ✅ Complete Feature Checklist

- [x] User Registration
- [x] User Login
- [x] User Logout
- [x] Create Entry
- [x] Read Entries
- [x] Update Entry
- [x] Delete Entry
- [x] Search Entries
- [x] Filter by Mood
- [x] View Analytics
- [x] Mood Charts
- [x] Responsive Design
- [x] Smooth Animations
- [x] Error Handling
- [x] Data Persistence

---

**Application Flow Complete! 🎉**

This flow diagram shows the complete user journey through your Daily Journal App.

