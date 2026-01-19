# 🎓 Study Buddy - Collaborative Learning Platform

[![Django](https://img.shields.io/badge/Django-4.1-092e20?style=flat-square&logo=django)](https://www.djangoproject.com/)
[![Python](https://img.shields.io/badge/Python-3.8+-3776ab?style=flat-square&logo=python)](https://www.python.org/)
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg?style=flat-square)](https://www.gnu.org/licenses/gpl-3.0)

Study Buddy is a modern, responsive web application designed for students and life-long learners to connect, create study rooms, and collaborate on various topics in real-time.

---

## ✨ Key Features

- **🏠 Interactive Dashboard:** View trending topics and active study rooms.
- **💬 Real-time Chat:** Engage in discussions within dedicated study rooms.
- **🏷️ Topic Management:** Categorize study rooms by topics for easy discovery.
- **👥 User Profiles:** Customize your bio, avatar, and track your activity.
- **🔍 Global Search:** Quickly find rooms or topics using the integrated search.
- **📱 Responsive Design:** Seamless experience across desktop and mobile devices.

---

## 🛠️ Tech Stack

- **Backend:** [Django](https://www.djangoproject.com/) (Python)
- **API:** [Django REST Framework](https://www.django-rest-framework.org/)
- **Frontend:** [Django Templates](https://docs.djangoproject.com/en/4.1/ref/templates/language/), CSS, JavaScript
- **Database:** SQLite (Default for development)
- **Environment:** [Python-Dotenv](https://github.com/theskumar/python-dotenv)

---

## 🚀 Getting Started

### Prerequisites

- Python 3.8 or higher
- pip (Python package installer)

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/your-username/study-buddy.git
   cd study-buddy
   ```

2. **Set up a virtual environment (Recommended):**
   ```bash
   python -m venv venv
   # On Windows
   venv\Scripts\activate
   # On Unix/macOS
   source venv/bin/activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure environment variables:**
   - Rename `.env.example` to `.env`
   - Update the `SECRET_KEY` and other settings as needed.

5. **Run migrations:**
   ```bash
   python manage.py makemigrations
   python manage.py migrate
   ```

6. **Create a superuser:**
   ```bash
   python manage.py createsuperuser
   ```

7. **Launch the development server:**
   ```bash
   python manage.py runserver
   ```

Access the application at `http://127.0.0.1:8000/`.

---

## 📖 API Documentation

The project includes basic API endpoints built with Django REST Framework:

- `GET /api/` - List all API routes.
- `GET /api/rooms/` - Retrieve all study rooms.
- `GET /api/rooms/<id>/` - Retrieve a specific study room.

---

## 🤝 Contributing

Contributions are what make the open-source community such an amazing place to learn, inspire, and create. Any contributions you make are **greatly appreciated**.

Please see [CONTRIBUTING.md](CONTRIBUTING.md) for details on our code of conduct, and the process for submitting pull requests.

---

## 📄 License

Distributed under the GNU GPL v3 License. See `LICENSE` for more information.

---

## 🛡️ Security

If you discover any security-related issues, please see [SECURITY.md](SECURITY.md) for reporting steps.

---

*Made with ❤️ for the community.*