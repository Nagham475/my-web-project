# 🌟 Local Services & Freelance Platform
# منصة الخدمات المحلية والعمل الحر

<div align="center">

**A comprehensive web-based platform connecting service providers with clients in Palestine**

[![PHP Version](https://img.shields.io/badge/PHP-8.2+-blue.svg)](https://www.php.net/)
[![MySQL](https://img.shields.io/badge/MySQL-8.0+-orange.svg)](https://www.mysql.com/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

</div>

---

## 📌 Project Information

- **Course:** Web Programming - ENGS3304
- **University:** Al-Aqsa University - Gaza, Palestine
- **Submission Date:** February 2026

---

## 🎯 About The Project

The Local Services & Freelance Platform is a full-stack web application designed to solve the challenge of finding reliable service providers in Palestine. The platform bridges the gap between clients seeking services and professional providers offering local services (electrical work, plumbing, carpentry, cleaning) and freelance services (graphic design, programming, video editing, translation).

### Key Features

✅ **Multi-Role Authentication System**
- Three user roles: Client, Service Provider, Administrator
- Secure login with password encryption
- Role-based access control

✅ **Service Management**
- Add, edit, and delete services
- Upload service images
- Set prices and locations
- Category-based organization

✅ **Advanced Search & Filtering**
- Search by category and city
- Filter by price range
- View provider ratings

✅ **Order System**
- Request services with detailed information
- Track order status (Pending, In Progress, Completed, Cancelled)
- Upload payment proof
- Order history and management

✅ **Rating & Review System**
- 1-5 star ratings
- Written reviews
- Average rating display
- Provider reputation building

✅ **Specialized Dashboards**
- Client Dashboard: View and manage orders
- Provider Dashboard: Manage services and track orders
- Admin Dashboard: Complete platform management

✅ **Fully Responsive Design**
- Mobile-first approach
- Works on all devices (mobile, tablet, desktop)
- Professional and modern UI

---

## 🛠 Tech Stack

### Frontend (Primary Focus - 90%)
- **HTML5** - Semantic markup
- **CSS3** - Modern styling with Flexbox & Grid
- **JavaScript** - Interactivity and validation
- **Responsive Design** - Mobile-first approach
- **Font Awesome** - Icons
- **Google Fonts** - Typography

### Backend (85%)
- **PHP 8.2+** - Server-side logic
- **MySQL/MariaDB** - Database
- **PDO** - Secure database connection
- **Session Management** - User authentication

### Development Tools
- **XAMPP** - Local development environment
- **phpMyAdmin** - Database management
- **Git & GitHub** - Version control
- **VS Code/Cursor** - Code editor

---

## 🤖 AI-Powered Development

This project was developed with strategic use of AI tools:

### Cursor AI (Primary Tool - 60%)
- Code generation and assistance
- Debugging and error fixing
- Code optimization
- Documentation

### Claude AI (Architecture - 30%)
- Database design
- Project planning
- Architecture decisions
- Code review

### ChatGPT (Learning - 10%)
- Quick solutions
- Concept explanation
- Learning new techniques

**Note:** All AI-generated code was thoroughly reviewed, understood, and customized to meet project requirements.

---

## 📦 Installation

### Prerequisites
- PHP 8.2 or higher
- MySQL 8.0 or MariaDB 10.4+
- Apache 2.4+
- XAMPP/WAMP/MAMP

### Quick Start

1. **Clone the repository**
```bash
git clone https://github.com/Nagham475/my-web-project.git
cd my-web-project
```

2. **Set up database**
- Open phpMyAdmin
- Create database: `local_services_db`
- Import `local_services_db.sql`

3. **Configure database connection**
Edit `includes/db.php`:
```php
$host = 'localhost';
$dbname = 'local_services_db';
$username = 'root';
$password = '';
```

4. **Start servers**
- Start Apache and MySQL in XAMPP
- Navigate to `http://localhost/my-web-project`

### Test Accounts

**Administrator:**
- Email: `admin@admin.com`
- Password: `admin123`

**Service Provider:**
- Email: `provider@gmail.com`
- Password: `provider123`

**Client:**
- Email: `client@gmail.com`
- Password: `client123`

---

## 📁 Project Structure

```
my-web-project/
│
├── admin/                  # Admin dashboard
├── actions/                # Action handlers
├── assets/                 # Static resources
│   ├── css/               # Stylesheets
│   ├── js/                # JavaScript files
│   ├── images/            # Images
│   └── uploads/           # Uploaded files
├── client/                 # Client pages
├── includes/              # Shared files
│   ├── db.php            # Database connection
│   ├── auth.php          # Authentication
│   ├── header.php        # Header template
│   └── footer.php        # Footer template
│
├── index.php              # Home page
├── login.php              # Login page
├── register.php           # Registration
├── services.php           # Services listing
├── service_detail.php     # Service details
├── dashboard.php          # Provider dashboard
├── client_dashboard.php   # Client dashboard
└── local_services_db.sql  # Database file
```

---

## 🗄 Database Schema

The database consists of 7 main tables:

1. **users** - All users (clients, providers, admins)
2. **providers** - Additional provider information
3. **categories** - Service categories
4. **services** - Available services
5. **orders** - Service orders
6. **reviews** - Ratings and reviews
7. **contact_messages** - Contact form messages

### Key Relationships
- users ↔ providers (1-to-1)
- providers → services (1-to-Many)
- services → orders (1-to-Many)
- orders → reviews (1-to-1)

---

## 🔒 Security Features

✓ **SQL Injection Prevention** - Prepared statements with PDO
✓ **Password Security** - Password hashing with `password_hash()`
✓ **Session Security** - Secure session management
✓ **Input Validation** - Comprehensive input sanitization
✓ **File Upload Security** - Type and size verification
✓ **XSS Prevention** - Output escaping with `htmlspecialchars()`

---

## 🎨 Design Highlights

### Frontend Excellence (90%)
- **Mobile-First Design** - Optimized for all screen sizes
- **Professional UI** - Modern and clean interface
- **Smooth Animations** - Enhanced user experience
- **Intuitive Navigation** - Easy to use
- **Fast Loading** - Optimized performance

### Color Palette
- Primary: #003366 (Dark Blue)
- Secondary: #3498db (Light Blue)
- Success: #27ae60 (Green)
- Danger: #e74c3c (Red)
- Background: #f5f5f5 (Light Gray)

---

## 📊 Project Statistics

- **Total Files:** 40+ PHP files
- **Database Tables:** 7 tables
- **Lines of Code:** ~3000+ lines
- **Development Time:** [Your time here]
- **Core Features:** 10+
- **Advanced Features:** 15+

---

## 🎓 Learning Outcomes

### Technical Skills
- Full-stack web development
- Responsive design implementation
- Database design and optimization
- Security best practices
- AI-assisted development

### Soft Skills
- Project planning and management
- Problem-solving
- Code documentation
- Version control with Git

---

## 🚀 Future Enhancements

- [ ] Integrated payment gateway
- [ ] Email/SMS notifications
- [ ] Live chat system
- [ ] Mobile application
- [ ] Advanced analytics dashboard
- [ ] Multi-language support
- [ ] API for third-party integration

---

## 📝 Documentation

- [Installation Guide](INSTALLATION_GUIDE.md)
- [Self Assessment](SELF_ASSESSMENT.md)
- [Project Report](Web_Programming_Final_Project_Report_English.docx)

---

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

---

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

---

## 📞 Contact

**Project Link:** [https://github.com/Nagham475/my-web-project](https://github.com/Nagham475/my-web-project)

---

## 🙏 Acknowledgments

- Al-Aqsa University - Faculty of Computer and Information Technology
- Course Instructor: [Instructor Name]
- AI Tools: Cursor AI, Claude AI, ChatGPT
- Open Source Community

---

<div align="center">

**Made with ❤️ in Palestine 🇵🇸**

⭐ Star this repository if you found it helpful!

</div>
