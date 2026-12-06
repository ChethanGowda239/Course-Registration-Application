📖Course Registration Application🎓

1. Project Overview

The Course Registration Application is a web-based application developed using Python Flask and MongoDB. It is designed to simplify student registration and course subscription management.

The system allows students to create accounts, log in, access their dashboard, and subscribe to different programming courses. It also provides administrator functionality to view registered student information.

The main objective is to reduce manual registration work and provide a simple platform for managing student and course information.

2. Key Features

Student Module
- Student registration.
- Student login.
- Student dashboard.
- View available courses.
- Subscribe to courses.
- Access subscribed course pages.
- Student logout.

Admin Module
- Separate administrator login.
- View registered student details.
- Manage administrator access through session-based authentication.

Available Courses
- Python
- Java
- SQL
- Web Programming
- Data Structures and Algorithms (DSA)
- C Programming
- C++ Programming

3. Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Flask | Backend web framework |
| MongoDB | Database management |
| PyMongo | Python integration with MongoDB |
| HTML | Web page structure |
| CSS | Web page styling |
| Jinja2 | Dynamic HTML templates |
| Visual Studio Code | Development environment |

4. Database Details

Database Name:** `course_db`

Collection Name:** `students`

The student collection stores information such as:
- Student name
- Email address
- Password
- Subscribed courses

5. Project Structure

```text
Course-Registration-Application/
│
├── MCA/
│   └── Project/
│       ├── app.py
│       ├── requirements.txt
│       │
│       ├── static/
│       │   ├── style.css
│       │   └── download.jpg
│       │
│       └── templates/
│           ├── index.html
│           ├── register.html
│           ├── student_login.html
│           ├── admin_login.html
│           ├── dashboard.html
│           ├── view.html
│           ├── about.html
│           ├── python.html
│           ├── java.html
│           ├── sql.html
│           ├── web.html
│           ├── dsa.html
│           ├── c.html
│           └── cpp.html
│
└── README.md
```

6. Installation and Execution

Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

Step 2: Navigate to the Project Folder

```bash
cd Course-Registration-Application/MCA/Project
```

Step 3: Create a Virtual Environment

```bash
python -m venv venv
```

Step 4: Activate the Virtual Environment

Windows:

```bash
venv\Scripts\activate
```

Step 5: Install Dependencies

```bash
pip install -r requirements.txt
```

Step 6: Start MongoDB

Make sure MongoDB is installed and running locally. The application connects to:

```text
mongodb://localhost:27017/
```

Step 7: Run the Application

```bash
python app.py
```

Step 8: Open the Application

Open your browser and visit:

```text
http://127.0.0.1:5000/
```

7. Learning Outcomes

This project demonstrates practical knowledge of:

- Python web application development.
- Flask routing and request handling.
- MongoDB database connectivity.
- CRUD-related database operations.
- Student registration and login workflows.
- Session management.
- HTML templates and CSS styling.
- Course subscription functionality.

8. Future Enhancements

- Password hashing and stronger authentication.
- Improved administrator dashboard.
- Course search and filtering.
- Student profile management.
- Email verification.
- Course progress tracking.
- Responsive user interface.
- Deployment to a cloud platform.

9. Conclusion

The Course Registration Application demonstrates how Python Flask and MongoDB can be used to develop a web-based student registration and course subscription platform. It provides basic student and administrator functionality and demonstrates practical concepts of backend development, database connectivity, and frontend integration.
