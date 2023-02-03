# Study Buddy

It is a web application where you can create topics and rooms according to your interests and chat.

## Usage

Run the following codes in order to configure the application.

```bash
$ python manage.py makemigrations
$ python manage.py migrate
$ python manage.py createsuperuser
```

Run the code below to start the application.

```bash
$ python manage.py runserver
```

### Example Requests

You can access the application from http://localhost:8000 address.

```
GET /api,  
GET /api/rooms
GET /api/rooms/:id
```