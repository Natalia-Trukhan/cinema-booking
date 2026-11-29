# Cinema Ticket Booking System

A console-based Python application built with object-oriented programming principles 
for managing a movie catalog, handling ticket bookings and cancellations, maintaining a favorites list, 
calculating discounts, and persisting data to JSON files.

## Features

* **Movie Catalog Management:** Add new movies, search by title or director, display available films, 
and delete movies with interactive selection and input validation.
* **Ticket Booking & Cancellation:** Create ticket bookings for a customer and movie, 
look up active bookings by customer name (case-insensitive), and interactively cancel specific bookings.
* **Favorites Management:** Add movies from the catalog to a personal favorites list, prevent duplicates, 
and remove entries from favorites.
* **Discount Calculation:** Calculate discounted prices from a base price and discount percentage 
via `BookingMovie.calculate_discount()`.
* **JSON Data Persistence:** Store and reload movie records (`film_list.json`), 
active bookings (`booking.json`), and favorite movies (`favorite_movie.json`) in UTF-8 format.

## Project Structure & Key Components

* **`main.py`** — Entry point (`prime()`) seeding sample movies, initializing managers, 
and running the interactive console menu (options `1`–`11`).
* **`src/movies.py`**:
  * `Movie` — Represents a film entity (`title`, `director`, `year`, `genre`, `description`, `duration`) 
  with property setters, validation rules, equality checks, and hashing support.
  * `OperationMovies` — Manages the main movie list, interactive film creation (`create_new_film()`), 
  search (`search_film()`), deletion (`delete_film_from_json()`), and `film_list.json` persistence.
  * `FavoriteManager` — Manages the user's favorite films (`add_favorite_film_to_json()`, 
  `delete_favorite_film_from_json()`) backed by `favorite_movie.json`.
* **`src/booking.py`**:
  * `BookingMovie` — Represents a booking (`movie_name`, `customer_name`, `number_tickets`) 
  with name/ticket validation, interactive creation (`create_new_booking()`), and `calculate_discount()`.
  * `BookingManager` — Manages active bookings, lookups (`get_user_booking()`), 
  interactive cancellation (`cancel_booking()`), and `booking.json` persistence.
* **JSON Storage Files** — `film_list.json`, `booking.json`, and `favorite_movie.json` hold serialized 
application data (defaulting to the current working directory when running the script).

## Running the Application

Run the entry point from the project root with Python so module imports resolve cleanly:

```bash
python main.py
```

Follow the on-screen menu prompts (`1` through `11`) to manage movies, bookings, favorites, or discounts.