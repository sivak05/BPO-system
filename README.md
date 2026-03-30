# Nexus BPO Management System

Welcome to the full-stack web-based BPO Management System! This project is designed specifically for a B.Tech IT mini project, balancing professional design with simple, organized, and beginner-friendly code.

## Folder Structure

```
/bpo-system
  ├── index.html        (Public Homepage)
  ├── login.html        (Admin Login Page)
  ├── dashboard.html    (Main Admin Dashboard)
  ├── database.sql      (Supabase Database Setup Script)
  ├── /css
  │   └── style.css     (Modern Custom CSS Styles)
  ├── /pages
  │   ├── about.html    (Information about BPO)
  │   ├── contact.html  (Contact Form)
  │   ├── clients.html  (Client Management)
  │   ├── employees.html(Employee Management)
  │   └── projects.html (Project Management)
  └── /js
      ├── config.js          (Supabase API Credentials)
      ├── supabase-client.js (Supabase Initialization)
      ├── auth.js            (Login Logic)
      ├── clients.js         (Client CRUD Logic)
      ├── employees.js       (Employee CRUD Logic)
      └── projects.js        (Project CRUD Logic)
```

## Setup Instructions

### 1. Database Setup (Supabase)

1. Go to [Supabase](https://supabase.com) and create a free account.
2. Click **"New Project"**, give it a name like `BPO Management System`, create a strong database password, and choose a region close to you.
3. Once the project is provisioned, go to the **"SQL Editor"** on the left menu (it looks like a `>` symbol).
4. Click **"New Query"**.
5. Open the `database.sql` file from your project folder, copy all of its contents, and paste it into the SQL Editor in Supabase.
6. Click the **"Run"** button. This will create all your tables (`admins`, `employees`, `clients`, `projects`) and insert a default admin user.

### 2. Connect Your Frontend

1. In Supabase, go to Project **Settings** (gear icon at the bottom left) -> **API**.
2. Copy the **Project URL**.
3. Copy the **Project API Key** (the one labeled `anon` `public`).
4. Open `/js/config.js` in your code editor.
5. Replace the placeholder text with your copied URL and Key:
   ```javascript
   const SUPABASE_URL = 'https://your-project-url.supabase.co';
   const SUPABASE_ANON_KEY = 'eyJhbGci...your-long-key';
   ```

### 3. Run the Project Locally

If you are using Visual Studio Code, the easiest way to run the project is using the **Live Server** extension:
1. Install "Live Server" from the VS Code Extensions panel.
2. Right-click on `index.html` and select **"Open with Live Server"**.
3. Your browser will automatically open the project at `http://127.0.0.1:5500`.

### 4. How to Test

1. From the homepage (`index.html`), navigate to **Admin Login**.
2. Enter the default admin credentials:
   - **Username**: `admin`
   - **Password**: `admin123`
3. Upon logging in, you'll be redirected to the Dashboard where you can:
   - Go to **Employees** -> Add multiple random employees and test delete functionality.
   - Go to **Clients** -> Add some clients.
   - Go to **Projects** -> Add some projects (notice the Client dropdown will dynamically load the clients you added in the previous step!).

## Important Notes for Your Mini Project Presentation
- **Frontend**: Built using purely standard HTML, CSS, and Vanilla JavaScript (No heavy frameworks like React/Angular, making it perfect for demonstrating fundamental web tech knowledge).
- **Backend**: Uses Supabase (PostgreSQL) directly from the client via the Supabase Javascript SDK CDN.
- **Design Concept**: Employs CSS Variables (Custom Properties), CSS Grid, Flexbox, responsive design logic, and Font-Awesome Icons.
- **Authentication**: Simple JWT-like flow (via `localStorage`) is simulated after validating credentials directly against the Supabase DB. This meets the criteria for simple user login.
