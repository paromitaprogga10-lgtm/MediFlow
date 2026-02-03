### Requirements
- PHP 7.0+
- MySQL 5.7+
- Apache/Nginx web server


## Usage

1. **Sign In**: Navigate to the home page and sign in with your credentials
2. **Dashboard**: Access role-specific dashboards based on user type
3. **Manage Data**: Use the navigation menu to manage patients, appointments, staff, etc.

## Project Structure

```
├── assets/           # CSS, JS, Images
├── controller/       # PHP controllers for business logic
├── view/            # PHP view files
├── Progga/          # Core application files
│   ├── controller/  # Application controllers
│   ├── models/      # Database models
│   └── core/        # Core framework files
└── index.php        # Entry point
```

## File Structure

- **Authentication**: Sign in/Sign up functionality in `view/auth_*.php`
- **Admin Panel**: Dashboard and management in `view/admin_*.php`
- **Patient Portal**: Patient-specific features in `view/patient_*.php`
- **Doctor Panel**: Doctor-specific features in `view/dashboard_doctor.php`
