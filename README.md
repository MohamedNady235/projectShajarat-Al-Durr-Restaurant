# Shajarat Al-Durr Restaurant

A Django restaurant website for مطعم شجرة الدر: menu browsing, online ordering, table reservations and a contact form, with an Arabic RTL interface built on Bootstrap.

## Demo

[Watch the ordering flow demo (1:16, Google Drive)](https://drive.google.com/file/d/13ujlm-Htem0JVnhZGOfFSpsYEMHhlGHK/view) - no sign-in needed, plays in the browser or downloads as MP4.

The recording walks through the home page, the menu, and placing an order end to end. It was captured on an earlier build of the site that was branded "Urban Bites" in English; the current code in this repository is the Arabic شجرة الدر version.

## Features

- Restaurant menu with categories and per-item detail pages
- Online order form with an order confirmation page
- Table reservation form
- Contact form (messages stored in the database and visible in Django admin)
- Gallery page
- Arabic RTL layout, responsive on mobile
- Django admin for menu items, orders, reservations and messages

## Technologies Used

- Python 3 / Django 6
- HTML5, CSS3, JavaScript
- Bootstrap 5 and Bootstrap Icons
- SQLite (default database)
- python-dotenv for local settings

## Pages

| URL | Page |
| --- | --- |
| `/` | Home |
| `/menu/` | Menu list |
| `/menu/<menu_item_id>/` | Menu item detail |
| `/orders/place/` | Place order |
| `/orders/<order_id>/confirmation/` | Order confirmation |
| `/reserve/` | Reserve a table |
| `/gallery/` | Gallery |
| `/about/` | About |
| `/contact/` | Contact |
| `/admin/` | Django admin |

## Project Structure

```text
projectShajarat-Al-Durr-Restaurant/
├── cafeteria/                 Django app
│   ├── models.py              Category, MenuItem, Order, OrderItem, Reservation,
│   │                          ContactMessage, Review, GalleryImage
│   ├── views.py, forms.py, urls.py, admin.py
│   └── migrations/
├── cafeteria_project/         Project settings and root URLconf
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py, wsgi.py
├── media/                     Uploaded images (gallery_images/, menu_images/)
├── static/
│   ├── css/styles.css
│   └── js/script.js
├── templates/                 base, navbar, footer, home, menu_list, menu_detail,
│                              place_order, order_confirmation, reserve_table,
│                              about, contact, gallery
├── manage.py
├── requirements.txt
├── README.md
└── .gitignore
```

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/MohamedNady235/projectShajarat-Al-Durr-Restaurant.git
   cd projectShajarat-Al-Durr-Restaurant
   ```

2. Create and activate a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate      # Linux / macOS
   venv\Scripts\activate         # Windows
   ```

3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

4. Optional: create a `.env` file in the project root to override the defaults:
   ```
   DJANGO_SECRET_KEY=your-secret-key
   DJANGO_DEBUG=1
   DJANGO_ALLOWED_HOSTS=localhost,127.0.0.1
   ```
   The project runs without it, using a development secret key and `DEBUG=1`.

5. Apply migrations:
   ```bash
   python manage.py migrate
   ```

6. Create an admin user (optional, needed for `/admin/`):
   ```bash
   python manage.py createsuperuser
   ```

7. Run the development server:
   ```bash
   python manage.py runserver
   ```
   Open http://127.0.0.1:8000/

## Database

SQLite is the default, configured in `cafeteria_project/settings.py`. The database file is not committed: run `python manage.py migrate` after cloning to create it.

## Future Improvements

- User accounts for customers, so orders and reservations are tied to a profile
- Online payment integration
- Menu search and filtering
- Kitchen-side dashboard for incoming orders
- Multilingual content (Arabic / English)

## Author

Mohamed Nady
