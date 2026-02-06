web: python manage.py migrate --no-input && python manage.py collectstatic --no-input && gunicorn yachay.wsgi --bind 0.0.0.0:$PORT
