# 🍃 Food Waste Management System

### Managing Leftover Food Wastage Using a Web Application

A web-based food donation and management platform developed as part of the **TCS iON Industry Internship Project**. The application aims to reduce food wastage by connecting food donors with people and organisations that need food.

---

## 📌 Project Overview

Food wastage is a major problem in society. Restaurants, hotels, hostels, households and other organisations often have surplus food that goes unused.

The Food Waste Management System provides a platform where food donors can list surplus food, receivers can request available food, and coordinators can monitor and manage donation activities.

The main objective is to reduce food wastage and encourage food redistribution through a simple and accessible web application.

## 🎯 Objectives

- Reduce leftover food wastage.
- Connect food donors with food receivers.
- Make food donation easier and more organised.
- Provide transparency in food donation activities.
- Allow coordinators to monitor food donations and requests.
- Promote social responsibility and sustainable food management.

## 👥 User Roles

The application supports three main stakeholders:

### 1. Food Donor
- Register and log in.
- Add surplus food details.
- Upload food images.
- Manage food listings.
- View incoming food requests.
- Accept or reject requests.
- Track donation history.

### 2. Food Receiver
- Register and log in.
- Browse available food.
- Search and filter food listings.
- Request available food.
- Track request status.
- Confirm food collection.

### 3. Coordinator
- Access the coordinator dashboard.
- Manage donor and receiver information.
- Monitor food listings.
- Monitor food requests.
- View donation statistics.
- Track food redistribution activities.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Website structure |
| CSS3 | Styling and responsive design |
| JavaScript | Frontend functionality |
| Python | Backend development |
| Flask | Web framework |
| SQLite | Database management |
| Jinja2 | HTML templating |
| Git & GitHub | Version control |

## ⚙️ Key Features

- Role-based user authentication.
- Separate dashboards for all three stakeholders.
- Food donation management.
- Food browsing and searching.
- Food request management.
- Donation status tracking.
- Coordinator management dashboard.
- Responsive user interface.
- SQLite database integration.

## 🏗️ Project Structure

```text
food-waste-management-system/
│
├── app.py
├── config.py
├── requirements.txt
├── README.md
├── .gitignore
│
├── database/
│   ├── db.py
│   └── schema.sql
│
├── routes/
│   ├── auth.py
│   ├── donor.py
│   ├── receiver.py
│   ├── coordinator.py
│   ├── food.py
│   └── requests.py
│
├── services/
│
├── templates/
│   ├── base.html
│   ├── index.html
│   ├── donor/
│   ├── receiver/
│   └── coordinator/
│
├── static/
│   ├── css/
│   ├── js/
│   ├── images/
│   └── uploads/
│
├── tests/
│
└── documentation/
```

*Note: The structure above represents the planned organisation. Update it if the final implementation differs.*

## 💻 Installation and Setup

Follow these steps to run the project locally.

### Prerequisites

- Python 3 installed.
- Visual Studio Code or another code editor.
- Git installed.
- A modern web browser.

### Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/food-waste-management-system.git
```

### Step 2: Navigate to the Project

```bash
cd food-waste-management-system
```

### Step 3: Create a Virtual Environment

```bash
python -m venv venv
```

### Step 4: Activate the Virtual Environment

**Windows:**

```bash
venv\Scripts\activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

### Step 5: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 6: Configure Environment Variables

Create a `.env` file if required by the application and configure the necessary settings.

Never commit production secrets or private credentials to GitHub.

### Step 7: Initialise the Database

Run the database initialisation command specified in the project configuration or README instructions.

### Step 8: Start the Application

```bash
python app.py
```

### Step 9: Open in Browser

```text
http://127.0.0.1:5000/
```

The application should now be accessible locally.

## 🧪 Testing

The application should be tested for:

- User registration and authentication.
- Role-based access control.
- Food listing creation and management.
- Food searching and filtering.
- Food request submission.
- Request approval and rejection.
- Food collection confirmation.
- Database operations.
- Input validation.
- Responsive design.

Refer to the testing documentation for test cases and actual test results.

## 🔐 Security

The application incorporates security measures such as:

- Password hashing.
- Server-side input validation.
- Role-based access control.
- Parameterised SQL queries.
- Secure session management.
- File upload validation.

## 🚀 Future Enhancements

Possible future improvements include:

- Location-based food discovery.
- Email and SMS notifications.
- Food donation analytics.
- Integration with NGOs and food distribution organisations.
- Map-based pickup locations.
- Mobile application support.

## 🌱 Expected Impact

The project aims to:

- Minimise avoidable food wastage.
- Improve access to surplus food.
- Encourage food donation.
- Support NGOs and community organisations.
- Promote sustainable food redistribution.

## 🎓 Internship Project Information

| Field | Details |
|---|---|
| Project Title | Managing Leftover Food Wastage Using a Web Application |
| Internship Platform | TCS iON |
| Project Type | Industry Internship Project |
| Application Type | Web Application |
| Frontend | HTML, CSS, JavaScript |
| Backend | Python Flask |
| Database | SQLite |

## 📄 Project Documentation

Additional project documents, including the project report, database design, diagrams and testing documentation, are available in the `documentation` folder.

## 👨‍💻 Developer

**Developed as part of the TCS iON Industry Internship Project.**

## 📜 License

This project is developed for educational and internship evaluation purposes.

---

**Project:** Food Waste Management System

**Mission:** Reduce Food Waste. Share Food. Support Communities. 🌱
