# InternshipTrackr

Project repository for CSCI 3308

## Team Members

- Alexander Jezierski
- Eder Santillan
- Riley Asmundson
- Vishnu Renganathan
-  Emma Gebbie
---

## Project Description

InternshipTrackr is an internship discovery and application management platform designed for college students who are actively searching for internships and preparing to enter the workforce.

Students often use several different websites, spreadsheets, calendars, and personal notes to manage their internship search. This can make it difficult to keep track of applications, deadlines, interviews, and offers.

Our project aims to solve this problem by providing one centralized platform where students can discover internship opportunities and manage every stage of the internship application process.

The application will provide users with a personalized dashboard where they can quickly view their application statuses, upcoming deadlines, interviews, and offers.

---

## Application Idea

For college students who need a convenient way to track internships and manage their applications, InternshipTrackr is an internship tracking application that helps users stay organized by tracking application progress, deadlines, interviews, and offers.

Unlike platforms such as LinkedIn or Handshake, InternshipTrackr combines internship discovery with comprehensive application management tools, allowing students to navigate the entire internship search process in one place.

### Problem

College students frequently apply to many internship opportunities across several different platforms.

Important information may be spread across:
- LinkedIn
- Handshake
- Company career websites
- Email
- Personal calendars
- Spreadsheets
- Notes

Managing all of these resources separately can make it difficult for students to remember deadlines, interview dates, application statuses, and other important information.

### Proposed Solution

InternshipTrackr will provide students with a centralized platform for managing their internship search.

Users will be able to:

- Create an account
- Log in securely
- Discover internship opportunities
- Save internship opportunities
- Track submitted applications
- Update application statuses
- Track deadlines
- Record interview dates
- Track internship offers
- View application progress from a personalized dashboard

---

### Required Features

- [ ] Login page
- [ ] Registration page
- [ ] Home page
- [ ] Server-to-database communication
- [ ] User information stored in database
- [ ] Password hashing
- [ ] Session management
- [ ] User logout
- [ ] Docker containerization

### Additional Features

- [ ] User profile page
- [ ] Admin functionality
- [ ] External API integration
- [ ] User activity/history storage

---

## Technology Stack

### Frontend

- HTML
- CSS
- JavaScript
- Handlebars

### Backend

- Node.js
- Express.js

### Database

- PostgreSQL

### Development / Deployment

- Docker
- Docker Compose
- Git
- GitHub

---

## Project Structure

```text
InternshipTrackr/
├── .gitignore
├── README.md
├── TeamMeetingLogs/
│   ├── introduction_meeting.txt
│   ├── 10-26 Meeting Minutes.txt
│   ├── 11-9 Meeting Notes.txt
│   └── 11-16 Meeting Minutes.txt
├── MilestoneSubmissions/
│   ├── Lab 8 Work/
│   │   ├── 011-4 - Lab 8  Work.txt
│   │   ├── Lab 8 Extra Credit.txt
│   │   └── Lab 8 Img/
│   │       ├── Use_Case_Diagram.png
│   │       └── Wireframes.png
│   ├── Release Notes/
│   │   ├── 11-2 Release Notes.txt
│   │   ├── 11-9 Release Notes
│   │   └── 11-16 release notes
│   └── uat-plan.md
├── ProjectSourceCode/
│   ├── .gitignore
│   ├── .env.test.example
│   ├── docker-compose.yaml
│   ├── docker-compose.test.yaml
│   ├── package.json
│   ├── package-lock.json
│   ├── init_data/
│   │   ├── create.sql
│   │   └── insert.sql
│   ├── src/
│   │   ├── index.js
│   │   ├── app.js
│   │   ├── db.js
│   │   ├── auth.js
│   │   ├── validateRegistration.js
│   │   ├── resources/
│   │   │   ├── css/
│   │   │   │   └── style.css
│   │   │   ├── js/
│   │   │   │   └── script.js
│   │   │   └── img/
│   │   │       └── temp
│   │   └── views/
│   │       ├── layouts/
│   │       │   └── main.hbs
│   │       ├── pages/
│   │       │   ├── home.hbs
│   │       │   ├── login.hbs
│   │       │   ├── register.hbs
│   │       │   ├── browse.hbs
│   │       │   ├── tracker.hbs
│   │       │   └── calendar.hbs
│   │       └── partials/
│   │           ├── header.hbs
│   │           ├── nav.hbs
│   │           └── footer.hbs
│   └── test/
│       ├── README.md
│       ├── server.spec.js
│       └── validation.spec.js
```

- `TeamMeetingLogs/`: Team meeting notes and minutes.
- `MilestoneSubmissions/`: Lab deliverables, wireframes, release notes, and the user acceptance testing plan.
- `ProjectSourceCode/`: Application code, dependencies, and Docker configurations.
- `init_data/`: SQL scripts for database initialization.
- `src/`: Server code, authentication, validation, templates, and static resources.
- `test/`: Automated tests and testing instructions.

---

## Database Design

### Tables

- users

| Column       | Type         | Constraints |
|--------------|--------------|-------------|
| username     | VARCHAR(50)  | PRIMARY KEY |
| password     | VARCHAR(60)  | NOT NULL    |
| email        | VARCHAR(100) | NOT NULL    |
| first_name   | VARCHAR(100) | NOT NULL    |
| last_name    | VARCHAR(100) | NOT NULL    |
| phone_number | VARCHAR(15)  |             |

- internships

| Column      | Type         | Constraints |
|-------------|--------------|-------------|
| id          | SERIAL       | PRIMARY KEY |
| title       | VARCHAR(100) | NOT NULL    |
| description | TEXT         | NOT NULL    |
| company     | VARCHAR(100) | NOT NULL    |
| location    | VARCHAR(100) | NOT NULL    |
| start_date  | DATE         | NOT NULL    |
| end_date    | DATE         | NOT NULL    |
| openings    | INT          | NOT NULL    |

- interviews

| Column         | Type        | Constraints                    |
|----------------|-------------|--------------------------------|
| id             | SERIAL      | PRIMARY KEY                    |
| internship_id  | INT         | FOREIGN KEY → internships(id)  |
| user_id        | VARCHAR(50) | FOREIGN KEY → users(username)  |
| interview_date | DATE        | NOT NULL                       |
| interview_time | TIME        | NOT NULL                       |
| status         | VARCHAR(20) | NOT NULL                       |

- applications

| Column           | Type        | Constraints                    |
|------------------|-------------|--------------------------------|
| id               | SERIAL      | PRIMARY KEY                    |
| internship_id    | INT         | FOREIGN KEY → internships(id)  |
| user_id          | VARCHAR(50) | FOREIGN KEY → users(username)  |
| application_date | DATE        | NOT NULL                       |
| status           | VARCHAR(20) | NOT NULL                       |

- internship_tags

| Column   | Type        | Constraints |
|----------|-------------|-------------|
| tag_id   | SERIAL      | PRIMARY KEY |
| tag_name | VARCHAR(50) | NOT NULL    |

- internship_to_tag

| Column        | Type | Constraints                            |
|---------------|------|----------------------------------------|
| internship_id | INT  | FOREIGN KEY → internships(id)          |
| tag_id        | INT  | FOREIGN KEY → internship_tags(tag_id)  |

### Relationships

| Table A     | Relationship | Table B          | Via                                |
|-------------|--------------|------------------|------------------------------------|
| users       | one-to-many  | applications     | applications.user_id               |
| internships | one-to-many  | applications     | applications.internship_id         |
| users       | one-to-many  | interviews       | interviews.user_id                 |
| internships | one-to-many  | interviews       | interviews.internship_id           |
| internships | many-to-many | internship_tags  | internship_to_tag (join table)     |

---

## Application Pages

### Home Page

Displays the logged-in user's dashboard, including application totals, interview and offer counts, application status summaries, and upcoming deadlines. Navigation provides access to other application features.

### Login Page

Allows existing users to log in using their email and password. Successful login creates a session and redirects to the home page. Invalid credentials display an error message.

### Registration Page

Allows new users to create an account by entering their first name, last name, email, and password. The application validates the information, hashes the password, and saves the account in PostgreSQL. Successful registration redirects to the login page, while duplicate accounts display an error message.

---

## API / Server Routes

| Method | Route | Description |
|---|---|---|
| GET | `/` | Home page |
| GET | `/login` | Display login page |
| POST | `/login` | Authenticate user |
| GET | `/register` | Display registration page |
| POST | `/register` | Register new user |
| GET | `/logout` | Log user out |
| GET | `/example` | Example route |

---

## Authentication and Security

### Password Hashing(Documentation in Progress)

During registration, passwords are hashed using `bcryptjs` with a salt factor of 10 before being stored in PostgreSQL. Bcrypt automatically generates a salt for each password. The database stores the resulting hash rather than the plaintext password.
During login, `bcrypt.compare()` checks the submitted password against the stored hash. Invalid credentials are rejected.

### Sessions

The application uses `express-session` to maintain login sessions. After successful authentication, it regenerates the session, stores the user's username in `req.session.username`, and saves the session before redirecting to `/home`.
The browser receives a session cookie named `internshiptrackr.sid`. The cookie has a one-hour maximum age, uses `httpOnly` and `sameSite: 'lax'`, and requires HTTPS when `NODE_ENV` is `production`. The session-signing secret is supplied through the `SESSION_SECRET` environment variable.
Logging out destroys the server-side session and clears the session cookie. The navigation uses `isLoggedIn` to display the appropriate login or logout options.
Sessions currently use the default in-memory store. Restarting the server clears active sessions. A persistent session store is needed for reliable production session management.


---

## Installation

### Prerequisites

Install:

- Git
- Docker
- Docker Desktop
- Node.js, if required for local development

### Clone the Repository

```bash
git clone <repository-url>
```

```bash
cd <repository-name>
```

### Environment Variables

Create a `.env` file if required.

Example:

```env
POSTGRES_USER=
POSTGRES_PASSWORD=
POSTGRES_DB=
SESSION_SECRET=
```

Do not commit passwords, API keys, or other secrets to GitHub.

---

## Running the Application

Start Docker Desktop.

Then run:

```bash
docker compose up
```

Or:

```bash
docker compose up -d
```

Application URL:

```text
http://localhost:3000
```

Stop the application with:

```bash
docker compose down
```

---

## Git / GitHub Workflow

### Workflow

1. Pull the latest changes.
2. Create or switch to your branch.
3. Make changes.
4. Commit changes.
5. Push your branch.
6. Create a pull request.
7. Review and merge.

Example:

```bash
git pull
git checkout -b feature/example
git add .
git commit -m "Add example feature"
git push origin feature/example
```
---

## Contributors

- Alexander Jezierski
- Eder Santillan
- Riley Asmundson
- Vishnu Renganathan
- Emma Gebbie
