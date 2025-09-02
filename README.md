# REST API Blogpost

A simple **Django REST Framework (DRF)** project for managing blog posts.  
This project demonstrates how to build and expose RESTful APIs using Django, including creating, retrieving, updating, and deleting blog posts.

---

## Features
- Create, Read, Update, and Delete (CRUD) blog posts
- Django REST Framework (DRF) powered APIs
- JSON-based responses
- Easy integration with frontend or third-party applications
- Built-in SQLite database (default) – can be switched to PostgreSQL/MySQL
- Ready for extensions like authentication, user management, and comments

---

## Tech Stack
- **Backend**: Django, Django REST Framework
- **Database**: SQLite (default)
- **Language**: Python 3.x

---

## Project Structure
mysite/
│── api/
│ ├── models.py # BlogPost model
│ ├── serializers.py # DRF serializers
│ ├── views.py # API views (CRUD logic)
│ ├── urls.py # API endpoints
│── mysite/
│ ├── settings.py # Django settings
│ ├── urls.py # Project-level routes
│── manage.py

yaml
Copy code

---

##  Installation & Setup

### 1. Clone the repository
```bash
git clone https://github.com/ipsita-23/REST-API-blogpost.git
cd REST-API-blogpost
2. Create & activate virtual environment
bash
Copy code
python -m venv venv
venv\Scripts\activate    # On Windows
source venv/bin/activate # On Linux/Mac
3. Install dependencies
bash
Copy code
pip install -r requirements.txt
4. Apply migrations
bash
Copy code
python manage.py makemigrations
python manage.py migrate
5. Run server
bash
Copy code
python manage.py runserver
Server will be available at:
http://127.0.0.1:8000/

 API Endpoints
Method	Endpoint	Description
GET	/api/posts/	List all blog posts
POST	/api/posts/	Create a new post
GET	/api/posts/<id>/	Retrieve a single post
PUT	/api/posts/<id>/	Update an existing post
DELETE	/api/posts/<id>/	Delete a post

Example Request (POST)
json
Copy code
POST /api/posts/
{
  "title": "My First Blog",
  "content": "This is my first blog post using Django REST API!"
}
Author
Ipsita – GitHub
