# StayNest – MERN Stack Rental Booking Platform

StayNest is a full-stack rental booking web application inspired by platforms like Airbnb. It allows users to explore properties, create listings, book stays, manage reservations, and share reviews.

## Features

### Authentication
- User registration and login.
- JWT-based authentication.
- Protected routes for authenticated users.

### Property Management
- Browse available properties.
- View property details.
- Create, edit, and delete property listings.
- Display property images, prices, locations, and guest capacity.

### Booking Management
- Book properties with check-in and check-out dates.
- View personal bookings.
- Cancel bookings.
- Host booking management and dashboard.

### Reviews and Ratings
- Submit reviews after completing an eligible stay.
- Rate properties from 1 to 5 stars.
- View guest reviews and average property ratings.

### Host Dashboard
- View booking statistics.
- Track confirmed and cancelled bookings.
- View booking-value summaries.
- Analyze property performance.

## Tech Stack

**Frontend**
- React.js
- Vite
- React Router
- Axios
- CSS

**Backend**
- Node.js
- Express.js

**Database**
- MongoDB
- Mongoose

**Authentication**
- JSON Web Tokens (JWT)
- bcryptjs

**Tools**
- Git and GitHub
- Postman
- VS Code

## Project Structure

```text
airbnb-clone/
├── client/
│   └── src/
│       ├── components/
│       ├── pages/
│       ├── App.jsx
│       └── index.css
│
├── server/
│   ├── config/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   └── server.js
│
└── README.md
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/akanshakinni2526-oss/airbnb-clone.git
cd airbnb-clone
```

### 2. Install frontend dependencies

```bash
cd client
npm install
npm run dev
```

### 3. Install backend dependencies

Open another terminal:

```bash
cd server
npm install
npm run dev
```

### 4. Environment Configuration

Create a `.env` file inside the `server` directory.

Configure your MongoDB connection string, JWT secret, and other environment variables required by the backend.

Never upload your `.env` file or secret credentials to GitHub.

## Application URLs

- Frontend: `http://localhost:5173`
- Backend: `http://localhost:5000`

## Future Enhancements

- Online payment integration.
- Advanced property search and filters.
- Wishlist functionality.
- Email notifications.
- Improved mobile responsiveness.

## Author

**Akansha Shah**

- GitHub: [akanshakinni2526-oss](https://github.com/akanshakinni2526-oss)
- LinkedIn: [Akansha Shah](https://linkedin.com/in/akansha-shah-97b010293/)

---

## Screenshots

### Homepage

![StayNest Homepage](homepage.png)

*StayNest – Find a place worth remembering.*
