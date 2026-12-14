# 📇 ContactBook – Contact Management Application

ContactBook is a secure contact management web application developed using Java and Spring Boot. It allows users to register, log in, and efficiently manage their personal contacts. Users can add, view, update, delete, and search contacts through a simple and user-friendly interface.

🌐 Live Demo: https://contactbook-qzmn.onrender.com/
---

## ✨ Features

### Authentication & Security
- User Registration and Login
- Secure Authentication using Spring Security
- OTP-based Email Verification
- Forgot Password and Password Reset
- Secure User Session Management

### Contact Management
- Add New Contacts
- View Contact Details
- Update Existing Contacts
- Delete Contacts
- Search Contacts
- Manage Personal Contact Information

### Additional Features
- Cloudinary Image Upload and Storage
- Email Integration
- Form Validation
- User-friendly Interface
- Database Integration

---

## 🧰 Tech Stack

| Part | Technology |
|---|---|
| Frontend | HTML5, CSS3, JavaScript |
| Backend | Java 17, Spring Boot |
| Framework | Spring MVC |
| Template Engine | Thymeleaf |
| ORM | Hibernate, Spring Data JPA |
| Security | Spring Security |
| Database | MySQL (TiDB Cloud) |
| Image Storage | Cloudinary |
| Email Service | Spring Mail, Resend API |
| Build Tool | Maven |
| Version Control | Git, GitHub |

---

## 📁 Project Structure

```text
ContactBook/
│
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/contact/
│   │   │       ├── controller/
│   │   │       ├── service/
│   │   │       ├── repository/
│   │   │       ├── entity/
│   │   │       ├── config/
│   │   │       └── ContactBookApplication.java
│   │   │
│   │   └── resources/
│   │       ├── templates/
│   │       │   ├── home.html
│   │       │   ├── login.html
│   │       │   ├── register.html
│   │       │   ├── contact.html
│   │       │   ├── about.html
│   │       │   ├── forgotForm.html
│   │       │   ├── verifyOTP.html
│   │       │   └── resetPassword.html
│   │       │
│   │       ├── static/
│   │       │   ├── css/
│   │       │   ├── js/
│   │       │   └── images/
│   │       │
│   │       └── application.properties
│   │
│   └── test/
│
├── pom.xml
├── mvnw
├── mvnw.cmd
└── README.md
```

---

## 🚀 How to Run Locally

### 1. Clone the Repository

```bash
git clone https://github.com/shubhamdhadse0827-cmd/ContactBook.git

cd ContactBook
```

### 2. Configure Environment Variables

Configure the required database, email and Cloudinary credentials before starting the application.

### 3. Start the Application

**For Windows:**

```bash
mvnw.cmd spring-boot:run
```

**For Linux / macOS:**

```bash
./mvnw spring-boot:run
```

### 4. Open in Browser

```text
http://localhost:8080
```

---

## 🔑 Environment Variables

Configure the following environment variables in your system or deployment platform.

| Variable | Description |
|---|---|
| DB_USERNAME | Database Username |
| DB_PASSWORD | Database Password |
| MAIL_USERNAME | Email Account |
| MAIL_PASSWORD | Email App Password |
| RESEND_API_KEY | Resend API Key |
| CLOUDINARY_CLOUD_NAME | Cloudinary Cloud Name |
| CLOUDINARY_API_KEY | Cloudinary API Key |
| CLOUDINARY_API_SECRET | Cloudinary API Secret |

**Note:** Never commit actual passwords, API keys, or secret credentials to GitHub.

---

## ☁️ Cloud Services

| Service | Purpose |
|---|---|
| TiDB Cloud | Cloud Database |
| Cloudinary | Contact Image Storage |
| Resend API | Email Integration |
| Gmail SMTP | Email Services |

---

## 👨‍💻 Author

**Shubham Dhadse**

Java Backend Developer

- **GitHub:** https://github.com/shubhamdhadse0827-cmd
- **Project Repository:** https://github.com/shubhamdhadse0827-cmd/ContactBook
