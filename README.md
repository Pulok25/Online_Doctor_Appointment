# Docsheba: Online Doctor Appointment and Patient Management System
 
A MERN-stack web application for booking doctor appointments and managing patient consultations, with separate roles for patients, doctors and admins.
 
## Features
 
**Patient**
- Register, activate the account and log in
- Search approved doctors by specialization and book an open slot
- Track appointments from a dashboard
- Pay an approved appointment's invoice (simulated, no payment gateway) and download it
- Download prescriptions as PDF
- File complaints and reply to them
 
**Doctor**
- Apply with qualifications, BMDC number and a photo
- Create, update and delete time slots
- Write prescriptions, which marks the appointment completed
 
**Admin**
- Approve, reject, ban or remove doctors
- Approve, cancel or reschedule appointments
- Handle patient complaints
 
## Engineering Highlights
 
- Slot booking uses an atomic database update to prevent double booking
- Overlapping and past-date slots are rejected
- Passwords are hashed with bcrypt; access is protected by JWT and role checks
- Rate limiting and Helmet security headers
 
## Tech Stack
 
| Layer | Technologies |
| --- | --- |
| Frontend | React 19, Vite, React Router, Axios, Tailwind CSS 4, daisyUI |
| Backend | Node.js, Express 5 |
| Database | MongoDB, Mongoose |
| Auth and security | JWT, bcrypt, Helmet, express-rate-limit |
| Files | Multer (image upload), PDFKit (PDF generation) |
 
## Getting Started
 
You need Node.js (current LTS) and MongoDB (local or Atlas).
 
```bash
git clone https://github.com/Pulok25/Online_Doctor_Appointment.git
cd Online_Doctor_Appointment
```
 
### Backend
 
Create `backend/.env`:
 
```env
SERVER_PORT=3001
MONGODB_URL=mongodb://localhost:27017/doctor-appointment
JWT_ACTIVATION_KEY=
JWT_ACCESS_KEY=
JWT_REFRESH_KEY=
CLIENT_ORIGIN=http://localhost:5173
```
 
The three JWT keys are required. Each must be different and at least 32 characters. Generate one with:
 
```bash
node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"
```
 
```bash
cd backend
npm install
npm run dev
```
 
### Frontend
 
```bash
cd frontend
npm install
npm run dev
```
 
Open `http://localhost:5173`. The frontend calls `http://localhost:3001/api` by default; set `VITE_API_URL` to change it.
 
### Create an admin
 
```bash
cd backend
npm run make:admin -- admin@example.com "your-strong-password"
```
 
The password must be at least 12 characters.
 
## API Overview
 
| Base path | Purpose |
| --- | --- |
| `/api/users` | Registration, activation, login, user list |
| `/api/doctors` | Applications, approval, doctor list and profile |
| `/api/slots` | Time slot management |
| `/api/appointments` | Booking, approval, rescheduling, payment, invoice |
| `/api/prescriptions` | Prescriptions and PDF download |
| `/api/complaints` | Patient complaints and admin responses |
 
## Project Structure
 
```
backend/src/
  config/  controller/  helper/  middlewares/  models/  router/
frontend/src/
  api/  Components/  context/  pages/  routes/
```
 
## Known Limitations
 
- No activation email is sent; the activation token is returned by the API
- Payments are simulated
- No automated tests
 