# Gym Management System Website

A modern gym website built with a React frontend and an Express backend for handling contact form submissions and email notifications.

## Overview

This project is a responsive fitness and gym landing page that showcases:

- Hero section and brand messaging
- Workout session highlights
- Gym gallery
- Membership pricing plans
- Contact form with email integration
- BMI calculator
- Modern UI with animations and toast notifications

## Tech Stack

Frontend:
- React
- Vite
- React Router DOM
- React Toastify
- Lucide React
- Axios

Backend:
- Node.js
- Express
- CORS
- Dotenv
- Nodemailer

## Project Structure

```text
Gym-managment-system-website/
├── backend/
│   ├── app.js
│   ├── package.json
│   ├── package-lock.json
│   └── utils/
│       └── sendEmail.js
├── my-app/
│   ├── src/
│   ├── public/
│   ├── package.json
│   ├── package-lock.json
│   ├── vite.config.js
│   ├── index.html
│   └── README.md
└── README.md
```

## Features

- Responsive landing page for a gym/fitness brand
- Workout schedule section
- Gallery showcase for gym environment and equipment
- Pricing cards for membership plans
- Contact form for customer inquiries
- SMTP-based email sending through backend API
- BMI calculator for users to estimate body mass index
- Dark-themed, modern UI

## Frontend Setup

Navigate to the frontend folder:

```bash
cd my-app
npm install
npm run dev
```

The app will start using Vite and run in development mode.

## Backend Setup

Navigate to the backend folder:

```bash
cd backend
npm install
```

Create a `.env` file in the `backend` directory with the following values:

```env
PORT=5000
FRONTEND_URL=http://localhost:5173
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_SERVICE=gmail
SMTP_MAIL=your-email@gmail.com
SMTP_PASSWORD=your-app-password
```

Then start the backend server:

```bash
npm start
```

## API Endpoint

The backend exposes a contact endpoint:

```http
POST /send/mail
```

### Request Body

```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "message": "I want to know more about gym memberships."
}
```

## Run the Full Project

In one terminal:

```bash
cd backend
npm start
```

In another terminal:

```bash
cd my-app
npm run dev
```

Open your browser and visit the local Vite URL (usually `http://localhost:5173`).

## Notes

- The frontend communicates with the backend for contact form submissions.
- SMTP credentials must be valid for the email feature to work.
- For Gmail, it is recommended to use an app-specific password if 2FA is enabled.

## License

This project is currently unlicensed unless otherwise specified.

## Author

Created for a gym website / fitness brand front-end and backend contact flow.

## Contribution

Feel free to fork the repository and improve the UI, backend functionality, or deployment setup.

---

If you want, I can also create a more polished version with badges, screenshots, deployment instructions, and a custom branding section for your gym name.
