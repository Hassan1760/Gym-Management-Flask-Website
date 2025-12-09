The 90's Gym Website

A modern Gym Management Website built with Flask, HTML, CSS, and Jinja2 templates. This project showcases membership plans, about us section, and a simple navigation interface.

Features

Home Page: Hero section with call-to-action button.

About Page: Highlights gym facilities and services.

Membership Page: Dynamic membership plans loaded from Flask backend.

Responsive Design: Works on desktop and mobile.

Styled with CSS: Modern, clean, and attractive UI.

Screenshots

(Add screenshots of your website here for clarity)

Technologies Used

Python 3

Flask

HTML5 / CSS3

Jinja2 Templating Engine

Installation

Clone the repository

git clone https://github.com/yourusername/your-repo-name.git
cd your-repo-name


Create a virtual environment

python -m venv venv


Activate the virtual environment

Windows:

venv\Scripts\activate


Mac/Linux:

source venv/bin/activate


Install dependencies

pip install flask

Running the App

Make sure you are in the project directory and virtual environment is active.

Run the Flask app:

python app.py


Open your browser and go to:

http://127.0.0.1:5000/

Project Structure
the-90s-gym/
│
├── static/
│   └── style.css          # CSS file for styling
├── templates/
│   ├── home.html          # Home page
│   ├── about.html         # About page
│   └── membership.html    # Membership page
├── app.py                 # Flask application
└── README.md              # Project documentation

Customization

Update membership plans in app.py.

Replace images and text in the templates folder.

Modify styling in static/style.css to match your brand.

License

This project is open-source and free to use.
