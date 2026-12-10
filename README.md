# Smart Skill Career

Smart Skill Career is a Django-based web application that helps users understand how their existing skills align with different career roles. Users can manage their profile and skills, set a career goal, review skill gaps, explore career recommendations, and take skill assessments.

## Features

- **User registration and login** – create an account and access a personal dashboard.
- **Profile management** – view and update profile information, including a profile photo.
- **Skill management** – add, edit, view, and delete skills; record proficiency, experience, and self-rating.
- **Career goal setting** – select a target career and provide career preferences.
- **Skill gap analysis** – compare a user's skills with the skills required for a selected career.
- **Career recommendations** – view career roles ranked by the percentage of required skills that match the user's skills.
- **Learning course recommendations** – see active courses associated with missing skills.
- **Skill assessment** – start an assessment, answer questions, and view the assessment result.

## Technology Stack

| Area | Technology |
|---|---|
| Backend | Python, Django |
| Database (configured in the project) | SQLite |
| Frontend | HTML, CSS, JavaScript |
| Image handling | Pillow |

The exact package versions are listed in `requirements.txt`.

## Project Structure

```text
smart_skill_career/
├── config/                 # Django project configuration
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
├── core/                   # Main application
│   ├── migrations/         # Database migrations
│   ├── models.py           # Database models
│   ├── forms.py            # Django forms
│   ├── views.py            # Application views and logic
│   ├── urls.py             # Application routes
│   └── admin.py
├── templates/              # HTML templates
│   ├── assessment/
│   ├── career/
│   ├── dashboard/
│   ├── profile/
│   ├── registration/
│   └── skills/
├── static/
│   ├── css/                # Stylesheets
│   └── js/                 # JavaScript files
├── media/                  # Uploaded profile photos (local development)
├── manage.py
└── requirements.txt
```

## Getting Started

### 1. Clone the repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd smart_skill_career
```

Replace `<YOUR_GITHUB_REPOSITORY_URL>` with the HTTPS or SSH URL of your GitHub repository.

### 2. Create and activate a virtual environment

**Windows (PowerShell / Command Prompt):**

```bash
python -m venv venv
venv\Scripts\activate
```

**macOS / Linux:**

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Apply database migrations

```bash
python manage.py migrate
```

### 5. (Optional) Create an admin account

```bash
python manage.py createsuperuser
```

### 6. Run the development server

```bash
python manage.py runserver
```

Open **http://127.0.0.1:8000/** in your browser.

## Main Application Routes

| Page | Route |
|---|---|
| Home | `/` |
| Register | `/register/` |
| Login | `/login/` |
| Dashboard | `/dashboard/` |
| Profile | `/profile/` |
| My Skills | `/skills/` |
| Add Skill | `/skills/add/` |
| Career Goal | `/career-goal/` |
| Skill Gap Analysis | `/skill-gap/` |
| Career Recommendations | `/career-recommendation/` |

Assessment pages are accessed through the assessment flow from the application.

## How It Works

1. Register and log in to the application.
2. Add skills and provide your proficiency and experience details.
3. Choose a target career in the Career Goal section.
4. Review the dashboard to see your current skill-match summary.
5. Open Career Recommendations to compare your skills with available career roles.
6. Use Skill Gap Analysis to identify missing skills and view related active courses.
7. Take a skill assessment and review the result.

## Notes

- This repository is configured for local development. Before deploying it publicly, configure production settings such as `DEBUG`, `ALLOWED_HOSTS`, a secure environment-based `SECRET_KEY`, HTTPS, static/media file hosting, and a production database as appropriate.
- Do not commit passwords, secret keys, personal database files, or private user-uploaded media.
- The included `requirements.txt` is the dependency reference for this project.

## Future Improvements

- Add automated tests for registration, skill management, recommendations, and assessments.
- Add deployment-specific configuration and environment-variable management.
- Add progress visualizations and richer learning-progress tracking.
- Improve accessibility and add responsive UI checks across devices.

## Author

**Snehal Kuber Chavan**

- GitHub: [snehalchavan09]([https://github.com/snehalchavan09](https://github.com/09snehalchavan/))
- LinkedIn: [snehalchavan09](https://www.linkedin.com/in/snehalchavan09/)
- Portfolio: [snehalkc.netlify.app](https://snehalkc.netlify.app/)

---

If you find this project useful, feel free to ⭐ the repository.
