# Job Portal Backend

A Django REST API backend for a job portal application featuring user authentication, job management, and application forms.

## Features

- **User Authentication**: Registration and login with Django's built-in auth system
- **Profile Management**: Automatic profile creation for users
- **Job Management**: CRUD operations for job listings with image uploads
- **Application Forms**: Job application submissions with resume and image uploads
- **Admin Interface**: Django admin panel for content management
- **File Uploads**: Support for job logos, applicant images, and resume files

## Tech Stack

- **Backend**: Django 6.0.2
- **API Framework**: Django REST Framework
- **Database**: SQLite (development)
- **Authentication**: Django Auth with Token-based API access
- **File Storage**: Local file system with media handling

## Quick Start

### Prerequisites

- Python 3.8+
- pip (Python package manager)

### Installation

1. **Clone the repository** (if not already done):
   ```bash
   git clone <repository-url>
   cd backend
   ```

2. **Create a virtual environment**:
   ```bash
   python -m venv venv
   venv\Scripts\activate  # On Windows
   ```

3. **Install dependencies**:
   ```bash
   pip install django djangorestframework django-cors-headers pillow
   ```

4. **Apply migrations**:
   ```bash
   python manage.py migrate
   ```

5. **Create a superuser** (optional, for admin access):
   ```bash
   python manage.py createsuperuser
   ```

6. **Run the development server**:
   ```bash
   python manage.py runserver
   ```

The API will be available at `http://127.0.0.1:8000/`

## API Endpoints

### Authentication

- `POST /register/` - User registration
  ```json
  {
    "first_name": "John",
    "last_name": "Doe",
    "username": "johndoe",
    "email": "john@example.com",
    "password": "securepassword"
  }
  ```

- `POST /api/auth/login/` - User login (requires additional auth setup)

### Profile

- `GET /profile/` - Get current user profile (requires authentication)

### Jobs

- `GET /jobs/` - List all jobs
- `POST /jobs/create/` - Create a new job (requires authentication)
  ```json
  {
    "title": "Software Engineer",
    "description": "Develop web applications...",
    "company_name": "Tech Corp",
    "location": "New York",
    "salary": "100000",
    "job_type": "FullTime"
  }
  ```
- `GET /jobs/<id>/` - Get specific job details
- `PUT /jobs/update/<id>/` - Update job (requires authentication)
- `DELETE /jobs/delete/<id>/` - Delete job (requires authentication)

### Applications

- `POST /apply/` - Submit job application
  ```json
  {
    "fullname": "John Doe",
    "email": "john@example.com",
    "phone": "123-456-7890",
    "graduation": "Bachelor's in CS",
    "passed_out_year": "2020",
    "collage_name": "State University",
    "fresher_experience": "2 years"
  }
  ```
  Note: Resume and image files are uploaded as multipart/form-data

## Models

### User
- Standard Django User model with profile extension

### Profile
- One-to-one relationship with User
- Auto-created when user registers

### Job
- Title, description, company info
- Logo image upload
- Job type (FullTime, Hybrid, WFH)
- Location and salary

### ApplicationForms
- Applicant details and contact info
- Resume file upload
- Applicant image upload
- Graduation and experience details

## File Uploads

Files are stored in the `media/` directory:
- `media/job_logos/` - Company logos
- `media/applicant_images/` - Applicant photos
- `media/resumes/` - Resume documents

## Admin Panel

Access the Django admin at `http://127.0.0.1:8000/admin/` using superuser credentials.

## Development

### Running Tests
```bash
python manage.py test
```

### Code Formatting
```bash
# Install black and isort
pip install black isort

# Format code
black .
isort .
```

### Database Reset
```bash
python manage.py flush  # Reset database
python manage.py migrate  # Reapply migrations
```

## Deployment

For production deployment:

1. Set `DEBUG = False` in `settings.py`
2. Configure proper database (PostgreSQL recommended)
3. Set up static/media file serving
4. Configure CORS settings
5. Use environment variables for secrets
6. Set up proper authentication tokens

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Run tests
5. Submit a pull request

## License

This project is licensed under the MIT License.