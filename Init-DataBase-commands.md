Before starting the app need to init DB:
python3 console >
>>> from app import db
>>> from app import app
>>> db.create_all(app=app)