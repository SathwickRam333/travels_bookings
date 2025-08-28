
# TravelLite (Frontend-Updated Main Pages)

This package contains **only frontend changes** (templates + static) for the main pages:
- Login, Register
- Dashboard
- Trips list
- Bookings

All backend/database logic remains unchanged. **No new technologies** were added; it still uses **Materialize CSS**.

## How to apply to your repo

1. Clone the original repo:
   ```bash
   git clone https://github.com/anthonyc1/TravelLite.git
   cd TravelLite/databaseProj
   ```
2. Copy the contents of `templates/` and `static/` from this ZIP into your project's corresponding folders (create them if missing).
3. (Optional) Include `.ebextensions/01_staticfiles.config` if deploying to AWS Elastic Beanstalk to serve collected static files via Nginx.
4. Run locally:
   ```bash
   python manage.py collectstatic
   python manage.py runserver
   ```

## AWS Deployment (Elastic Beanstalk + RDS MySQL, no extra libs)

- Make sure `DEBUG=False` and set `ALLOWED_HOSTS` to your EB domain/custom domain.
- Set `STATIC_ROOT = BASE_DIR / 'staticfiles'` in `settings.py`.
- Provision **RDS MySQL** and update `DATABASES` in `settings.py` using environment variables.
- Initialize and deploy:
  ```bash
  pip install awsebcli
  eb init -p python-3.11 travellite
  eb create travellite-env
  eb setenv DB_NAME=... DB_USER=... DB_PASSWORD=... DB_HOST=... DB_PORT=3306
  eb deploy
  eb ssh --command "python manage.py migrate"
  ```

> Note: `.ebextensions/01_staticfiles.config` in this ZIP maps `/static/` to your collected static directory without adding any third-party packages.
