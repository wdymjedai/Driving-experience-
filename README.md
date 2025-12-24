# 🚗 Supervised Driving Log

A modern web application for tracking and managing supervised driving experiences. Perfect for learner drivers to log their practice sessions, analyze driving patterns, and prepare for their driving test.

## ✨ Features

### 📊 Comprehensive Tracking
- **Detailed Session Logging** - Record date, time, kilometers, and conditions for each drive
- **Weather Conditions** - Track driving experience in various weather scenarios
- **Traffic Density** - Log experience in different traffic conditions
- **Road Types** - Document experience on highways, city streets, residential areas, etc.
- **Surface Quality** - Record road surface conditions

### 📈 Analytics & Visualization
- **Statistics Dashboard** - Visual charts showing driving patterns across different conditions
- **Progress Tracking** - Monitor total kilometers and number of driving sessions
- **Data Tables** - Organized tables with sorting and filtering capabilities
- **Summary Views** - Complete overview of all logged experiences

### 🎨 Modern Design
- **Responsive Layout** - Works seamlessly on desktop, tablet, and mobile devices
- **Sidebar Navigation** - Fixed left sidebar for easy access to all features
- **Modern UI** - Clean, gradient-based design with smooth animations
- **Purple Theme** - Cohesive color scheme with gradient headers and buttons

### 🔐 User Management
- **Secure Authentication** - User registration and login system
- **Session Management** - Secure PHP sessions
- **Personal Dashboard** - Each user has their own driving log

## 🛠️ Technologies Used

### Backend
- **PHP 7.4+** - Server-side scripting
- **MySQL** - Database management
- **PDO** - Database abstraction layer for security

### Frontend
- **HTML5** - Semantic markup
- **CSS3** - Modern styling with CSS Grid and Flexbox
- **JavaScript** - Interactive features
- **jQuery** - DOM manipulation and AJAX
- **jQuery UI** - Date picker functionality
- **Chart.js** - Data visualization

### Architecture
- **Object-Oriented PHP** - Clean, modular code structure
- **MVC Pattern** - Separation of concerns
- **RESTful Principles** - Organized routing

## 📁 Project Structure

```
Backend Project Yusif/
├── assets/
│   ├── css/
│   │   └── style.css           # Main stylesheet
│   ├── images/                 # Image assets
│   └── js/
│       ├── form-validation.js  # Form validation
│       └── table-features.js   # DataTables configuration
├── database/
│   ├── database.sql            # Main database schema
│   └── database_users.sql      # User authentication tables
├── includes/
│   ├── classes/
│   │   ├── BaseModel.php       # Base model for database operations
│   │   ├── Database.php        # Database connection class
│   │   ├── DrivingExperience.php # Driving experience model
│   │   ├── Models.php          # Reference data models
│   │   └── User.php            # User authentication model
│   ├── config.example.php      # Configuration template
│   ├── config.php              # Database configuration
│   └── functions.php           # Helper functions
├── pages/
│   ├── add-experience.php      # Add new driving experience
│   ├── edit-experience.php     # Edit existing experience
│   ├── delete-experience.php   # Delete experience
│   ├── process-experience.php  # Process form submissions
│   ├── update-experience.php   # Update experience handler
│   ├── statistics.php          # Statistics and charts
│   └── summary.php             # Summary of all experiences
├── index.php                   # Dashboard/Home page
├── login.php                   # User login
├── register.php                # User registration
├── logout.php                  # Logout handler
└── README.md                   # This file
```

## 🚀 Installation

### Prerequisites
- PHP 7.4 or higher
- MySQL 5.7 or higher
- Apache/Nginx web server
- Modern web browser

### Setup Steps

1. **Clone or Download the Project**
   ```bash
   git clone <repository-url>
   cd "Backend Project Yusif"
   ```

2. **Configure Database**
   - Copy `includes/config.example.php` to `includes/config.php`
   - Update database credentials in `config.php`:
     ```php
     define('DB_HOST', 'localhost');
     define('DB_NAME', 'your_database_name');
     define('DB_USER', 'your_username');
     define('DB_PASS', 'your_password');
     ```

3. **Import Database**
   - Create a new MySQL database
   - Import `database/database.sql` for the main structure
   - Import `database/database_users.sql` for user authentication

4. **Configure Web Server**
   - Point your web server document root to the project folder
   - Ensure PHP is enabled
   - Enable `mod_rewrite` if using Apache

5. **Set Permissions**
   ```bash
   chmod 755 pages/
   chmod 644 includes/config.php
   ```

6. **Access the Application**
   - Navigate to `http://localhost/your-project-folder`
   - Register a new account
   - Start logging driving experiences!

## 📖 Usage

### Getting Started

1. **Register an Account**
   - Click on "Register here" on the login page
   - Fill in your details (username, email, full name, password)
   - Submit to create your account

2. **Log In**
   - Enter your username and password
   - Access your personal dashboard

3. **Add Driving Experience**
   - Click "Add Experience" in the sidebar
   - Fill in the form with:
     - Date and time of drive
     - Kilometers traveled
     - Weather conditions
     - Traffic density
     - Road type
     - Surface quality
     - Optional notes
   - Submit to save

4. **View Summary**
   - Click "Summary" to see all logged experiences
   - View detailed table with all information
   - Edit or delete entries as needed

5. **Analyze Statistics**
   - Click "Statistics" for visual analytics
   - View tables showing breakdown by conditions
   - Interactive charts display driving patterns

## 🎯 Key Features Explained

### Dashboard (Home)
- Quick stats: Total sessions, total kilometers, average per session
- Recent experiences preview
- Quick action buttons

### Add Experience Form
- Modern, user-friendly interface
- Date picker for easy date selection
- Validation to ensure data quality
- Dropdown menus for conditions
- Optional notes field

### Summary Page
- Complete table of all driving experiences
- Sortable columns
- Search functionality (via DataTables)
- Edit/Delete actions for each entry
- Total kilometers calculation

### Statistics Page
- **Tables Section**: Organized data by weather, traffic, road type, and surface
- **Charts Section**: Visual representations using Chart.js
- Pie/bar charts for each category
- Easy-to-understand visualizations

## 🔒 Security Features

- **Password Hashing** - Secure password storage using PHP's password_hash()
- **SQL Injection Protection** - Prepared statements with PDO
- **XSS Prevention** - Input sanitization and output escaping
- **CSRF Protection** - Session-based validation
- **Authentication Required** - Protected pages require login

## 🎨 Design Highlights

- **Modern Gradient UI** - Purple gradient theme (#667eea to #764ba2)
- **Smooth Animations** - Transitions and hover effects
- **Responsive Design** - Mobile-first approach
- **Fixed Sidebar** - Easy navigation on desktop
- **Card-Based Layout** - Clean, organized information display
- **Modern Forms** - Enhanced input fields with focus effects

## 🔧 Configuration

### Database Configuration
Edit `includes/config.php`:
```php
define('DB_HOST', 'localhost');
define('DB_NAME', 'driving_log');
define('DB_USER', 'root');
define('DB_PASS', '');
define('DB_CHARSET', 'utf8mb4');
```

### Timezone Settings
Adjust in `includes/functions.php`:
```php
date_default_timezone_set('Your/Timezone');
```

## 📊 Database Schema

### Main Tables
- **users** - User accounts and authentication
- **driving_experiences** - Logged driving sessions
- **weather_conditions** - Reference data for weather
- **traffic_density** - Reference data for traffic
- **road_types** - Reference data for road types
- **surface_quality** - Reference data for surface conditions

## 🤝 Contributing

Contributions are welcome! To contribute:
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📝 License

This project is created for educational purposes. Feel free to use and modify as needed.

## 👨‍💻 Author

Developed by Yusif
- Project Type: Backend Development with PHP & MySQL
- Focus: Object-Oriented Programming, Database Design, Modern UI/UX

## 🙏 Acknowledgments

- Chart.js for data visualization
- jQuery and jQuery UI for enhanced interactivity
- DataTables for table functionality
- Modern CSS techniques for responsive design

## 📧 Support

For questions or issues, please create an issue in the repository or contact the developer.

---

**Happy Driving! Stay Safe on the Road! 🚗💨**
