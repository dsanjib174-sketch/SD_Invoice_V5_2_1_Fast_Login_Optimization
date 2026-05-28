# SD Invoice V5.2.1 Fast Login Optimization

Optimizations:
- Fast bootstrap mode
- Removed repeated DB schema checks
- Faster login loading
- Faster branch loading
- Lazy-loaded update images
- Cached login assets
- Reduced Render cold-start delay impact

Login:
Client: demo@sdinvoice.com / admin / 1234

Superadmin:
URL: /admin
Email: superadmin@sdinvoice.com
User: superadmin
Password: admin123

Environment Variables:
SECRET_KEY=sdinvoice123
DATABASE_URL=Your PostgreSQL External URL

Build Command:
pip install -r requirements.txt

Start Command:
gunicorn app:app
