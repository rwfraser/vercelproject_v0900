# Vercel Django Project

A Django 6.0 web application configured for deployment on Vercel.

## Project Details

- **Python Version**: 3.14.0
- **Django Version**: 6.0
- **Deployment Platform**: Vercel

## Features

- Django 6.0 with Python 3.14 support
- Configured for Vercel serverless deployment
- WhiteNoise for static file serving
- PostgreSQL database support via dj-database-url
- Environment variable configuration for production

## Local Development Setup

### Prerequisites

- Python 3.14
- Git
- GitHub CLI (gh)

### Installation

1. Clone the repository:
```bash
git clone https://github.com/rwfraser/vercelproject_v0900.git
cd vercelproject_v0900
```

2. Create and activate virtual environment:
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

4. Run migrations:
```bash
python manage.py migrate
```

5. Create a superuser (optional):
```bash
python manage.py createsuperuser
```

6. Run development server:
```bash
python manage.py runserver
```

Visit `http://127.0.0.1:8000/` to view the application.

## Deployment to Vercel

### Prerequisites

1. Create a Vercel account at https://vercel.com
2. Install Vercel CLI: `npm install -g vercel`

### Deploy

1. Login to Vercel:
```bash
vercel login
```

2. Deploy the project:
```bash
vercel
```

3. For production deployment:
```bash
vercel --prod
```

### Environment Variables

Configure the following environment variables in your Vercel project settings:

- `SECRET_KEY`: Django secret key (generate a new one for production)
- `DEBUG`: Set to `False` for production
- `ALLOWED_HOSTS`: Your Vercel domain (e.g., `yourproject.vercel.app`)
- `DATABASE_URL`: PostgreSQL connection string (optional, uses SQLite locally)

Example for production:
```
SECRET_KEY=your-secret-key-here
DEBUG=False
ALLOWED_HOSTS=yourproject.vercel.app
```

### Database Setup

For production, you'll need a PostgreSQL database. Recommended providers:

- [Supabase](https://supabase.com) (Free tier available)
- [Neon](https://neon.tech) (Free tier available)
- [ElephantSQL](https://www.elephantsql.com) (Free tier available)

Once you have a database, add the `DATABASE_URL` environment variable in Vercel.

## Project Structure

```
vercelproject_v0900/
├── vercel_app/          # Django project settings
│   ├── settings.py      # Project settings (configured for Vercel)
│   ├── urls.py          # URL routing
│   └── wsgi.py          # WSGI application
├── build_files.sh       # Vercel build script
├── vercel.json          # Vercel configuration
├── requirements.txt     # Python dependencies
├── manage.py            # Django management script
├── .gitignore           # Git ignore file
└── README.md            # This file
```

## Configuration Files

### vercel.json

Configures Vercel deployment:
- Uses `@vercel/python` for Python runtime
- Defines static file routing
- Sets up WSGI application entry point

### build_files.sh

Build script that:
- Installs Python dependencies
- Collects static files for serving

## Technologies Used

- **Django 6.0**: Web framework
- **Python 3.14**: Programming language
- **WhiteNoise**: Static file serving
- **dj-database-url**: Database URL parsing
- **psycopg2-binary**: PostgreSQL adapter
- **Vercel**: Deployment platform

## Contributing

Co-Authored-By: Warp <agent@warp.dev>

## License

This project is open source and available under the MIT License.
