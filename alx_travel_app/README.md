# ALX Travel App - Milestone 3: API Development

This project implements a RESTful API for managing travel listings and bookings using Django REST Framework (DRF).

## Features
- **CRUD Operations**: Full Create, Read, Update, Delete for Listings and Bookings via ModelViewSets.
- **API Endpoints**:
  - `/api/listings/` - Manage property listings.
  - `/api/bookings/` - Handle user bookings.
- **Documentation**: Interactive Swagger UI at `/swagger/` and ReDoc at `/redoc/`.
- **Authentication**: Read-only for listings, authenticated for bookings.

## Setup
1. `pip install -r requirements.txt`
2. `python manage.py migrate`
3. `python manage.py runserver`
4. Test with Postman or visit `/swagger/`.

## Models
- **Listing**: Title, description, price, location, owner.
- **Booking**: Listing FK, guest, check-in/out, total price.

Built with Django 4.2+ and DRF.
