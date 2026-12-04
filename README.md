# Cars Dealership – Full-Stack Developer Capstone Project

**Project name:** Best Cars Dealership Review Portal

A responsive full-stack web application for **Cars Dealership**, a national car retailer in the U.S.
Users can browse dealership branches across the country, filter them by state, read customer reviews,
and (after signing in) post their own reviews. Each review is analyzed by a sentiment-analysis
microservice and shown with a positive, neutral, or negative icon.

## Features
- Home, About Us, and Contact Us pages
- User registration, login, and logout
- List of all dealerships, filter by state
- Dealer details page with reviews and sentiment icons
- Post a review for a dealer (logged-in users only)
- Django admin to manage Car Makes and Car Models

## Architecture and technologies
| Part | Technology |
|---|---|
| Frontend | React, Bootstrap |
| Main web app and proxy services | Django (SQLite for users, car makes and models) |
| Dealers and reviews API | Node.js, Express, MongoDB (Docker) |
| Sentiment analyzer | Python Flask + NLTK VADER, deployed on IBM Cloud Code Engine |
| CI/CD | GitHub Actions (flake8 and JSHint linting) |
| Deployment | Docker, Kubernetes |

## Author
Bui Ngoc Phuong Uyen
