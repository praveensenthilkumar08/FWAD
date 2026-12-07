Ex.05 Complex Problem: Restaurant Website
AIM

To develop a static Restaurant website to display the food items and services provided by them.

DESIGN STEPS

Step 1: Requirement collection.
The site needs three pages (Home, Menu, Reservation), a shared navigation bar and footer, a categorised menu (Starters, Main Course, Desserts, Beverages), a services section, customer reviews, and a table reservation form.

Step 2: Creating the layout using HTML and CSS.
Use semantic tags (header, nav, main, section, footer) and one shared style.css. Use CSS Grid for the cards and Flexbox for the navigation bar.

Step 3: Updating the sample content.
Add dishes with prices, services, reviews and contact details.

Step 4: Choose the appropriate style and color scheme.
Deep red (#b22222), golden yellow (#f4b400) and cream (#fff8e7), with Georgia for headings and Arial for body text.

Step 5: Validate the layout in various browsers.
Open the site in Chrome, Firefox and Edge, and test mobile widths with DevTools.

Step 6: Validate the HTML code.
Check each page with the W3C Markup Validation Service (validator.w3.org) and fix any errors.

Step 7: Publish the website in Localhost.
Put all files in one folder, then run:

bash
cd restaurant-website
python -m http.server 8000

Open http://localhost:8000 in the browser. (Alternatively, use the VS Code Live Server extension.)

PROGRAM

Folder structure

restaurant-website/
├── index.html
├── menu.html
├── reservation.html
└── style.css

index.html

html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Spice Garden - Home</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header>
    <h1>Spice Garden</h1>
    <nav>
      <a href="index.html" class="active">Home</a>
      <a href="menu.html">Menu</a>
      <a href="reservation.html">Reservation</a>
    </nav>
  </header>

  <main>
    <section class="hero">
      <h2>Taste the Tradition</h2>
      <p>Authentic South and North Indian cuisine, served fresh every day.</p>
      <a href="menu.html" class="btn">View Menu</a>
    </section>

    <section>
      <h2>Our Services</h2>
      <ul class="services">
        <li>Dine-in</li>
        <li>Home Delivery</li>
        <li>Takeaway</li>
        <li>Party &amp; Catering</li>
      </ul>
    </section>

    <section class="alt">
      <h2>Chef's Specials</h2>
      <div class="grid">
        <div class="card">
          <h3>Chicken Biryani</h3>
          <p>Basmati rice cooked with spiced chicken and herbs.</p>
          <span class="price">₹250</span>
        </div>
        <div class="card">
          <h3>Paneer Butter Masala</h3>
          <p>Soft paneer in a rich, creamy tomato gravy.</p>
          <span class="price">₹210</span>
        </div>
        <div class="card">
          <h3>Masala Dosa</h3>
          <p>Crispy dosa filled with spiced potato masala.</p>
          <span class="price">₹90</span>
        </div>
      </div>
    </section>

    <section>
      <h2>What Our Customers Say</h2>
      <div class="grid">
        <blockquote class="card">"The biryani was the best I have had in Chennai!"<br><strong>- Arun K.</strong></blockquote>
        <blockquote class="card">"Great ambience and quick service. Perfect for family dinners."<br><strong>- Meena S.</strong></blockquote>
        <blockquote class="card">"Home delivery was on time and the food was still hot."<br><strong>- Rahul V.</strong></blockquote>
      </div>
    </section>

    <section class="alt">
      <h2>Contact Us</h2>
      <p>12, Main Road, Avadi, Chennai - 600054</p>
      <p>Phone: +91 98765 43210 | Email: hello@spicegarden.com</p>
      <p>Open daily: 11:00 AM - 11:00 PM</p>
    </section>
  </main>

  <footer>
    <p>&copy; 2026 Spice Garden. All rights reserved.</p>
  </footer>
</body>
</html>

menu.html

html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Spice Garden - Menu</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header>
    <h1>Spice Garden</h1>
    <nav>
      <a href="index.html">Home</a>
      <a href="menu.html" class="active">Menu</a>
      <a href="reservation.html">Reservation</a>
    </nav>
  </header>

  <main>
    <section>
      <h2>Starters</h2>
      <div class="grid">
        <div class="card"><h3>Gobi 65</h3><p>Crispy spiced cauliflower fry.</p><span class="price">₹120</span></div>
        <div class="card"><h3>Chicken 65</h3><p>Spicy deep-fried chicken bites.</p><span class="price">₹180</span></div>
        <div class="card"><h3>Paneer Tikka</h3><p>Grilled paneer marinated in yogurt and spices.</p><span class="price">₹170</span></div>
      </div>
    </section>

    <section class="alt">
      <h2>Main Course</h2>
      <div class="grid">
        <div class="card"><h3>Chicken Biryani</h3><p>Basmati rice cooked with spiced chicken.</p><span class="price">₹250</span></div>
        <div class="card"><h3>Veg Fried Rice</h3><p>Wok-tossed rice with fresh vegetables.</p><span class="price">₹150</span></div>
        <div class="card"><h3>Paneer Butter Masala</h3><p>Creamy tomato gravy with soft paneer.</p><span class="price">₹210</span></div>
        <div class="card"><h3>Butter Naan</h3><p>Soft tandoor-baked bread with butter.</p><span class="price">₹40</span></div>
      </div>
    </section>

    <section>
      <h2>Desserts</h2>
      <div class="grid">
        <div class="card"><h3>Gulab Jamun</h3><p>Warm milk dumplings in sugar syrup.</p><span class="price">₹70</span></div>
        <div class="card"><h3>Ice Cream</h3><p>Vanilla, chocolate or strawberry.</p><span class="price">₹80</span></div>
      </div>
    </section>

    <section class="alt">
      <h2>Beverages</h2>
      <div class="grid">
        <div class="card"><h3>Filter Coffee</h3><p>Traditional South Indian decoction coffee.</p><span class="price">₹40</span></div>
        <div class="card"><h3>Fresh Lime Soda</h3><p>Sweet or salted, served chilled.</p><span class="price">₹50</span></div>
        <div class="card"><h3>Masala Chai</h3><p>Tea brewed with ginger and cardamom.</p><span class="price">₹30</span></div>
      </div>
    </section>
  </main>

  <footer>
    <p>&copy; 2026 Spice Garden. All rights reserved.</p>
  </footer>
</body>
</html>

reservation.html

html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Spice Garden - Reservation</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header>
    <h1>Spice Garden</h1>
    <nav>
      <a href="index.html">Home</a>
      <a href="menu.html">Menu</a>
      <a href="reservation.html" class="active">Reservation</a>
    </nav>
  </header>

  <main>
    <section>
      <h2>Book a Table</h2>
      <form class="booking" action="#" method="get">
        <label for="name">Name</label>
        <input type="text" id="name" name="name" required>

        <label for="phone">Phone</label>
        <input type="tel" id="phone" name="phone" required>

        <label for="date">Date</label>
        <input type="date" id="date" name="date" required>

        <label for="time">Time</label>
        <input type="time" id="time" name="time" required>

        <label for="guests">Number of Guests</label>
        <select id="guests" name="guests">
          <option>1</option>
          <option>2</option>
          <option>3-4</option>
          <option>5-8</option>
          <option>9+</option>
        </select>

        <label for="notes">Special Requests</label>
        <textarea id="notes" name="notes" rows="3"></textarea>

        <button type="submit" class="btn">Reserve</button>
      </form>
    </section>
  </main>

  <footer>
    <p>&copy; 2026 Spice Garden. All rights reserved.</p>
  </footer>
</body>
</html>

style.css

css
* { margin: 0; padding: 0; box-sizing: border-box; }

body {
  font-family: Arial, sans-serif;
  background: #fff8e7;
  color: #333;
  line-height: 1.6;
}

header {
  background: #b22222;
  color: #fff;
  padding: 15px 30px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  position: sticky;
  top: 0;
  z-index: 10;
}

header h1 { font-family: Georgia, serif; }

nav a {
  color: #fff;
  text-decoration: none;
  margin-left: 20px;
  font-weight: bold;
  padding-bottom: 3px;
}

nav a:hover, nav a.active { color: #f4b400; border-bottom: 2px solid #f4b400; }

.hero {
  padding: 100px 20px;
  background: linear-gradient(135deg, #b22222, #f4b400);
  color: #fff;
}

.hero h2 { font-size: 2.8rem; color: #fff; }
.hero p { margin: 15px 0 25px; font-size: 1.2rem; }

.btn {
  display: inline-block;
  background: #fff;
  color: #b22222;
  padding: 10px 25px;
  border: none;
  border-radius: 25px;
  text-decoration: none;
  font-weight: bold;
  cursor: pointer;
  font-size: 1rem;
}

.btn:hover { background: #f4b400; color: #fff; }

section { padding: 50px 30px; text-align: center; }
section h2 { color: #b22222; font-family: Georgia, serif; margin-bottom: 25px; }
.alt { background: #fdebc8; }

.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
  gap: 20px;
  max-width: 1000px;
  margin: auto;
}

.card {
  background: #fff;
  padding: 20px;
  border-radius: 10px;
  box-shadow: 0 3px 8px rgba(0, 0, 0, 0.15);
  transition: transform 0.3s;
}

.card:hover { transform: translateY(-6px); }
.card h3 { color: #b22222; margin-bottom: 8px; }
.price { display: block; margin-top: 10px; font-weight: bold; color: #d98e00; font-size: 1.2rem; }

blockquote.card { font-style: italic; }

.services {
  list-style: none;
  display: flex;
  justify-content: center;
  flex-wrap: wrap;
  gap: 15px;
}

.services li {
  background: #b22222;
  color: #fff;
  padding: 12px 25px;
  border-radius: 25px;
}

.booking {
  max-width: 450px;
  margin: auto;
  text-align: left;
  background: #fff;
  padding: 25px;
  border-radius: 10px;
  box-shadow: 0 3px 8px rgba(0, 0, 0, 0.15);
}

.booking label { display: block; margin: 12px 0 4px; font-weight: bold; color: #b22222; }

.booking input, .booking select, .booking textarea {
  width: 100%;
  padding: 8px;
  border: 1px solid #ccc;
  border-radius: 5px;
  font-size: 1rem;
}

.booking .btn { background: #b22222; color: #fff; margin-top: 20px; width: 100%; }
.booking .btn:hover { background: #f4b400; }

footer {
  background: #333;
  color: #fff;
  text-align: center;
  padding: 15px;
}

@media (max-width: 600px) {
  header { flex-direction: column; }
  nav a { margin: 0 8px; }
  .hero h2 { font-size: 2rem; }
}
OUTPUT

Include screenshots of:

Home page (hero, services, specials, reviews, contact) at http://localhost:8000/index.html
Menu page showing all four categories
Reservation page with the booking form
Mobile view using DevTools responsive mode
The W3C HTML validation result showing no errors
The terminal showing python -m http.server 8000 running
RESULT

Thus the static Restaurant website to display the food items and services was designed using HTML and CSS, hosted on localhost, and executed successfully.
