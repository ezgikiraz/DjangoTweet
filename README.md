# DjangoTweet

A simple Twitter-like social app built with Django.
Users can sign up, log in, create tweets, and delete only their own posts.
This project demonstrates Django authentication, templating, form handling, and basic CRUD operations.

---

## 🚀 Features
- User registration (Sign Up)
- User login & logout
- Post a tweet
- List all tweets
- Delete only your own tweets (permission restricted)
- Responsive UI with Bootstrap
- Secure authentication using Django's built-in auth system

## 🛠️ Technologies Used
- Python 3
- Django 5
- HTML / CSS / Bootstrap
- SQLite (local development database)

## 📂 Project Structure
DjangoTweet/
├── djangotweet/         # Project settings & configs
├── tweetapp/            # App: models, views, urls
├── templates/           # HTML templates
├── manage.py            # Django management file
└── .gitignore           # Git ignore rules

## ▶️ How to Run This Project Locally
1. Clone the repository:
   git clone https://github.com/ezgikiraz/DjangoTweet.git
   cd DjangoTweet

2. Create a virtual environment:
   python3 -m venv venv
   source venv/bin/activate   (macOS / Linux)
   venv\Scripts\activate    (Windows)

3. Install required packages:
   pip install django

4. Run database migrations:
   python manage.py migrate

5. Start the development server:
   python manage.py runserver

6. Open the project in your browser:
   http://127.0.0.1:8000/

## 🔐 Authentication Logic
- Only logged-in users can create or delete tweets.
- A user can only delete their own tweets. This is enforced in the backend view logic.

## 📌 Future Improvements
- User profile pages
- Tweet likes or comments
- Pagination for tweet list
- Dark mode UI
- REST API (Django REST Framework)

## 📄 License
This project is for educational purposes. Feel free to fork and improve it!

