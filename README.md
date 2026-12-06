Django CRUD Application for Student Records
PROGRAM

Step 1: Create the project and app (terminal)

bash
pip install django
django-admin startproject studentproject
cd studentproject
python manage.py startapp studentapp

Step 2: Register the app, studentproject/settings.py

python
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'studentapp',          # added
]

Step 3: Model, studentapp/models.py

python
from django.db import models

class Student(models.Model):
    name = models.CharField(max_length=100)
    email = models.EmailField()

    def __str__(self):
        return self.name

Step 4: Run migrations (terminal)

bash
python manage.py makemigrations
python manage.py migrate

Step 5: Views, studentapp/views.py

python
from django.shortcuts import render, redirect, get_object_or_404
from .models import Student

# READ
def home(request):
    students = Student.objects.all()
    return render(request, 'home.html', {'students': students})

# CREATE
def add(request):
    if request.method == 'POST':
        name = request.POST.get('name')
        email = request.POST.get('email')
        Student.objects.create(name=name, email=email)
    return redirect('home')

# UPDATE
def update(request, id):
    student = get_object_or_404(Student, id=id)
    if request.method == 'POST':
        student.name = request.POST.get('name')
        student.email = request.POST.get('email')
        student.save()
    return redirect('home')

# DELETE
def delete(request, id):
    student = get_object_or_404(Student, id=id)
    if request.method == 'POST':
        student.delete()
    return redirect('home')

Step 6: App URLs, create studentapp/urls.py

python
from django.urls import path
from . import views

urlpatterns = [
    path('', views.home, name='home'),
    path('add/', views.add, name='add'),
    path('update/<int:id>/', views.update, name='update'),
    path('delete/<int:id>/', views.delete, name='delete'),
]

Step 7: Project URLs, studentproject/urls.py

python
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include('studentapp.urls')),
]

Step 8: Template, create studentapp/templates/home.html

html
<!DOCTYPE html>
<html>
<head>
    <title>Student CRUD</title>
    <style>
        body { font-family: Arial, sans-serif; margin: 30px; }
        table { border-collapse: collapse; width: 80%; margin-top: 15px; }
        th, td { border: 1px solid #444; padding: 8px; text-align: center; }
        th { background: #f0f0f0; }
        input { padding: 5px; }
        button { padding: 5px 10px; cursor: pointer; }
        .del { background: #e74c3c; color: white; border: none; }
        .upd { background: #3498db; color: white; border: none; }
        .add { background: #27ae60; color: white; border: none; }
    </style>
</head>
<body>
    <h1>Student Management System</h1>

    <!-- CREATE -->
    <h2>Add Student</h2>
    <form method="POST" action="{% url 'add' %}">
        {% csrf_token %}
        <input type="text" name="name" placeholder="Name" required>
        <input type="email" name="email" placeholder="Email" required>
        <button type="submit" class="add">Add</button>
    </form>

    <!-- READ -->
    <h2>Student Records</h2>
    <table>
        <tr>
            <th>ID</th>
            <th>Name</th>
            <th>Email</th>
            <th>Update</th>
            <th>Delete</th>
        </tr>
        {% for s in students %}
        <tr>
            <td>{{ s.id }}</td>

            <!-- UPDATE -->
            <form method="POST" action="{% url 'update' s.id %}">
                {% csrf_token %}
                <td><input type="text" name="name" value="{{ s.name }}" required></td>
                <td><input type="email" name="email" value="{{ s.email }}" required></td>
                <td><button type="submit" class="upd">Update</button></td>
            </form>

            <!-- DELETE -->
            <td>
                <form method="POST" action="{% url 'delete' s.id %}">
                    {% csrf_token %}
                    <button type="submit" class="del">Delete</button>
                </form>
            </td>
        </tr>
        {% empty %}
        <tr><td colspan="5">No records found</td></tr>
        {% endfor %}
    </table>
</body>
</html>

Step 9: Run the server (terminal)

bash
python manage.py runserver

Open http://127.0.0.1:8000/ in the browser.

OUTPUT

Terminal output after running the server:

Django version 5.x, using settings 'studentproject.settings'
Starting development server at http://127.0.0.1:8000/
Quit the server with CTRL-BREAK.

Browser output at http://127.0.0.1:8000/:

1. Initial page (no records)

Student Management System
Add Student:  [Name] [Email] (Add)

Student Records
| ID | Name | Email | Update | Delete |
|        No records found               |

2. After adding students (Create and Read)

| ID | Name   | Email             | Update   | Delete   |
| 1  | Arun   | arun@gmail.com    | (Update) | (Delete) |
| 2  | Priya  | priya@gmail.com   | (Update) | (Delete) |

3. After updating (the name in row 2 is edited to "Priya K" and Update is clicked)

| 2  | Priya K | priya@gmail.com  | (Update) | (Delete) |

4. After deleting (Delete is clicked on row 1)

| 2  | Priya K | priya@gmail.com  | (Update) | (Delete) |

(Take screenshots of each of these four browser states for your record.)

RESULT

A Django-based CRUD web application was successfully developed to perform Create, Read, Update, and Delete operations on student records using SQLite as the backend database.

Notes:

Replace 5.x in the terminal output with the version you actually have (check with python -m django --version).
You can optionally register the model in studentapp/admin.py to also manage records from /admin:
python
from django.contrib import admin
from .models import Student
admin.site.register(Student)

Ex.07 Restaurant Website
Date:
AIM:
To develop a static Restaurant website to display the food items and services provided by them.
DESIGN STEPS:
Step 1:
Requirement collection.
Step 2:
Creating the layout using HTML and CSS.
Step 3:
Updating the sample content.
Step 4:
Choose the appropriate style and color scheme.
Step 5:
Validate the layout in various browsers.
Step 6:
Validate the HTML code.
Step 7:
Publish the website in the given URL.
PROGRAM:
OUTPUT:
RESULT:
The program for designing software company website using HTML and CSS is completed successfully.

Ex.07 Restaurant Website
AIM

To develop a static Restaurant website to display the food items and services provided by them.

DESIGN STEPS

Step 1: Requirement collection. The website needs a home banner, a menu of food items with prices, a services section, and contact details.

Step 2: Creating the layout using HTML and CSS. Use a sticky navigation bar, a hero banner, and CSS Grid cards for the menu and services, all in a single index.html file.

Step 3: Updating the sample content. Add sample dishes, prices, services, address, and timings.

Step 4: Choose the appropriate style and color scheme. Use warm colors (deep red #b22222, gold #f4b400, cream #fff8e7) with a serif heading font to suit a restaurant.

Step 5: Validate the layout in various browsers. Open the page in Chrome, Firefox, and Edge, and check it at mobile width with the developer tools.

Step 6: Validate the HTML code. Check the code at https://validator.w3.org.

Step 7: Publish the website in the given URL. Upload index.html to the hosting URL provided (for example GitHub Pages or Netlify) and open the link.

PROGRAM

index.html

html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Spice Garden Restaurant</title>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body { font-family: Arial, sans-serif; background: #fff8e7; color: #333; line-height: 1.6; }

        /* Navigation */
        nav { background: #b22222; position: sticky; top: 0; display: flex;
              justify-content: space-between; align-items: center; padding: 14px 40px; }
        nav h2 { color: #f4b400; font-family: Georgia, serif; }
        nav a { color: #fff; text-decoration: none; margin-left: 22px; font-weight: bold; }
        nav a:hover { color: #f4b400; }

        /* Hero */
        .hero { background: linear-gradient(135deg, #b22222, #7a1111); color: #fff;
                text-align: center; padding: 100px 20px; }
        .hero h1 { font-family: Georgia, serif; font-size: 3em; color: #f4b400; }
        .hero p { font-size: 1.2em; margin: 15px 0 25px; }
        .btn { background: #f4b400; color: #222; padding: 12px 28px; text-decoration: none;
               border-radius: 25px; font-weight: bold; }

        /* Sections */
        section { padding: 60px 40px; text-align: center; }
        section h2 { font-family: Georgia, serif; color: #b22222; font-size: 2em; margin-bottom: 30px; }
        .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 25px; }
        .card { background: #fff; border-radius: 12px; padding: 25px;
                box-shadow: 0 3px 10px rgba(0,0,0,0.15); }
        .card:hover { transform: translateY(-5px); transition: 0.3s; }
        .card .icon { font-size: 3em; }
        .card h3 { color: #b22222; margin: 10px 0 5px; }
        .price { color: #27ae60; font-weight: bold; font-size: 1.1em; }
        .alt { background: #fdecc8; }

        /* Footer */
        footer { background: #333; color: #fff; text-align: center; padding: 20px; }
    </style>
</head>
<body>

    <nav>
        <h2>Spice Garden</h2>
        <div>
            <a href="#home">Home</a>
            <a href="#menu">Menu</a>
            <a href="#services">Services</a>
            <a href="#contact">Contact</a>
        </div>
    </nav>

    <div class="hero" id="home">
        <h1>Welcome to Spice Garden</h1>
        <p>Authentic flavours, freshly cooked, served with love.</p>
        <a href="#menu" class="btn">View Menu</a>
    </div>

    <section id="menu">
        <h2>Our Menu</h2>
        <div class="grid">
            <div class="card"><div class="icon">🍛</div><h3>Chicken Biryani</h3>
                <p>Aromatic basmati rice with tender chicken.</p><p class="price">₹250</p></div>
            <div class="card"><div class="icon">🥘</div><h3>Paneer Butter Masala</h3>
                <p>Cottage cheese in a rich tomato gravy.</p><p class="price">₹200</p></div>
            <div class="card"><div class="icon">🍕</div><h3>Veg Pizza</h3>
                <p>Loaded with fresh vegetables and cheese.</p><p class="price">₹220</p></div>
            <div class="card"><div class="icon">🍔</div><h3>Burger Combo</h3>
                <p>Juicy burger with fries and a drink.</p><p class="price">₹180</p></div>
            <div class="card"><div class="icon">🥗</div><h3>Fresh Salad</h3>
                <p>Healthy mix of seasonal vegetables.</p><p class="price">₹120</p></div>
            <div class="card"><div class="icon">🍨</div><h3>Ice Cream Sundae</h3>
                <p>Creamy dessert with chocolate topping.</p><p class="price">₹100</p></div>
        </div>
    </section>

    <section id="services" class="alt">
        <h2>Our Services</h2>
        <div class="grid">
            <div class="card"><div class="icon">🍽️</div><h3>Dine-In</h3>
                <p>Comfortable family seating with AC.</p></div>
            <div class="card"><div class="icon">🛵</div><h3>Home Delivery</h3>
                <p>Hot food delivered to your door.</p></div>
            <div class="card"><div class="icon">🥡</div><h3>Takeaway</h3>
                <p>Order ahead and pick up quickly.</p></div>
            <div class="card"><div class="icon">🎉</div><h3>Party &amp; Catering</h3>
                <p>Birthdays, weddings and corporate events.</p></div>
        </div>
    </section>

    <section id="contact">
        <h2>Contact Us</h2>
        <p>📍 12, Main Road, Tambaram, Chennai - 600045</p>
        <p>📞 +91 98765 43210</p>
        <p>✉️ info@spicegarden.com</p>
        <p>🕒 Open daily: 11:00 AM – 11:00 PM</p>
    </section>

    <footer>
        <p>&copy; 2026 Spice Garden Restaurant. All rights reserved.</p>
    </footer>

</body>
</html>
OUTPUT

Open index.html in the browser (or the published URL). The page shows these sections from top to bottom:

[ Spice Garden        Home  Menu  Services  Contact ]   <- red sticky navbar

        Welcome to Spice Garden                        <- red hero banner
   Authentic flavours, freshly cooked, served with love.
                  ( View Menu )

                      Our Menu
 [Chicken Biryani ₹250] [Paneer Butter Masala ₹200] [Veg Pizza ₹220]
 [Burger Combo ₹180]    [Fresh Salad ₹120]          [Ice Cream Sundae ₹100]

                    Our Services
 [Dine-In] [Home Delivery] [Takeaway] [Party & Catering]

                    Contact Us
 Address, phone, email, opening hours

 © 2026 Spice Garden Restaurant. All rights reserved.   <- dark footer

(Take screenshots of the full page in the desktop view and the mobile view, plus the W3C validator "No errors" result and the published URL.)

RESULT

The program for designing a restaurant website using HTML and CSS was completed successfully.# FWAD
Ex.07 Restaurant Website
