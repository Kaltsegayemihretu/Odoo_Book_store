# Bookstore Management — Odoo 17

An Odoo add-on for managing bookstore inventory, authors, genres and reporting.

## Features

- Book records with author, publisher, ISBN, price, stock, genres and cover image
- Automatic book-age calculation and scheduled archiving
- Author creation wizard and many-to-many genre assignment
- Chatter, change tracking and automated activities
- Book summary reports and Kanban, list and form views
- Documented unit tests and demo data

## Requirements

- Odoo 17 and Python 3.10+
- PostgreSQL
- wkhtmltopdf for PDF reporting

## Installation

1. Clone this repository and extract `book_store.zip`.
2. Place the `book_store` module in your configured Odoo addons directory.
3. Restart Odoo and update the Apps list.
4. Install the module, or upgrade an existing installation using `python odoo/odoo-bin -c odoo.conf -u book_store`.
5. Open http://localhost:8069 and navigate to Book Store.

## Usage

Use **Book Store → Books → Manage Books** to maintain inventory and **Book Store → Reports → Book Summary** to filter reports by genre, stock and age. The original documentation describes low-stock reminders, archive notifications and an author creation wizard.

## Verification

The features above are based on the original module documentation; the packaged add-on has not been independently executed during this documentation update.

## Contact

Telegram: https://t.me/Justkaltsegaye
