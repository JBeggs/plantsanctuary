# Plant Sanctuary (Django content server)

Django 3.2 / django-cms 3.9 project (`contentserver/`) with apps for `users`, `products`, `orders`, `payment` and a REST `api`. A vendored copy of django-allauth sits in `allauth/`. Last worked on in June 2023 and not deployed. Newer plant-shop work lives in the `plant-sanctuary` repo (Next.js).

## Configuration

Secrets are read from the environment (see `.env.example`): `SECRET_KEY` (required), `DB_PASSWORD` (MySQL, database `plantsanctuary$content_server` on 127.0.0.1) and `STRIPE_SECRET_KEY`.

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
export SECRET_KEY=... DB_PASSWORD=...
python manage.py migrate && python manage.py runserver
```

## Basic requirements

- Python3.8 or Greater
- Django==3.2.19
- django-allauth latest
- django-cms==3.9.0 


### Django CMS modules
* djangocms-admin-style==2.0.2
* djangocms-attributes-field==2.1.0
* djangocms-bootstrap4==2.0.0
* djangocms-file==3.0.0
* djangocms-googlemap==2.0.0
* djangocms-icon==2.0.0
* djangocms-installer==2.0.0
* djangocms-link==3.1.1
* djangocms-picture==3.0.0
* djangocms-style==3.0.0
* djangocms-text-ckeditor==4.0.0
* djangocms-video==3.0.0
