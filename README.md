# Whimstay

Whimstay is a full-stack travel listing web application built with Node.js, Express, MongoDB, and EJS.
Users can sign up, log in, create listings, upload listing images, add reviews, and view map-based listing locations.
[visit the website](https://whimstay.onrender.com/)

## Tech Stack

- Node.js + Express
- MongoDB + Mongoose
- EJS + EJS-Mate templates
- Passport.js (local authentication)
- Joi (request validation)
- Cloudinary + Multer (image uploads)
- Mapbox Geocoding SDK
- Connect-Mongo + Express Session + Flash messages

## Features

- User authentication (signup, login, logout)
- Create, read, update, delete listings
- Owner-based authorization for edit/delete listing actions
- Image upload support through Cloudinary
- Geocoding of listing location with Mapbox
- Add and delete reviews
- Review-author authorization for review deletion
- Flash messages for user feedback

## Project Structure

```text
controllers/   Request handlers for listings, reviews, users
models/        Mongoose models (Listing, Review, User)
routes/        Express route modules
views/         EJS pages and shared layout/partials
public/        Static assets (CSS/JS)
utils/         Helper utilities and custom error wrapper
init/          Seed scripts and initial sample data
```

## Prerequisites

- Node.js (project engine currently set to 22.14.0)
- MongoDB Atlas connection string (or local MongoDB)
- Cloudinary account
- Mapbox token

## Environment Variables

Create a `.env` file in the project root and add:

```env
CLOUD_NAME=your_cloudinary_cloud_name
CLOUD_API_KEY=your_cloudinary_api_key
CLOUD_API_SECRET=your_cloudinary_api_secret
MAP_TOKEN=your_mapbox_token
ATLASDB_URL=your_mongodb_connection_string
SECRET=your_session_secret
```

## Installation

1. Install dependencies:

```bash
npm install
```

2. Start the app:

```bash
node app.js
```

3. Open in browser:

```text
http://localhost:8080
```

## Optional: Seed Initial Listing Data

You can seed sample listings using:

```bash
node init/index.js
```

Note: The seed script uses a hardcoded local MongoDB URL by default.

## Routes Overview

### Listing Routes

- `GET /` - Home page
- `GET /listings` - Show all listings
- `GET /listings/new` - New listing form (auth required)
- `POST /listings` - Create listing (auth required)
- `GET /listings/:id` - Show listing details
- `GET /listings/:id/edit` - Edit listing form (owner only)
- `PUT /listings/:id` - Update listing (owner only)
- `DELETE /listings/:id` - Delete listing (owner only)

### Review Routes

- `POST /listings/:id/reviews` - Create review (auth required)
- `DELETE /listings/:id/reviews/:reviewId` - Delete review (review author only)

### User Routes

- `GET /signup` - Signup form
- `POST /signup` - Register user
- `GET /login` - Login form
- `POST /login` - Authenticate user
- `GET /logout` - Logout user


## Notes

- Sessions are persisted in MongoDB using `connect-mongo`.
- Images are uploaded to Cloudinary via `multer-storage-cloudinary`.
- Listing locations are geocoded and saved as GeoJSON coordinates.
