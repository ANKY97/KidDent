# KidDent - Pediatric Dental Patient Management System

A comprehensive web-based platform designed for dental professionals to manage pediatric patient records, including pre-operative, intra-operative, and post-operative documentation, medical imaging, and appointment management with automated reminders.

## Features

### 📋 Patient Management
- Complete patient profiles with demographics and medical history
- Pre-operative assessment and notes
- Intra-operative procedure documentation
- Post-operative care instructions and follow-up notes
- Treatment planning and tracking

### 📸 Media Management
- Upload and organize procedure photographs
- Store and manage X-ray images
- Annotate and compare imaging over time
- Secure cloud storage integration

### 📅 Appointment System
- Schedule and manage appointments
- Automated reminder notifications to dentist (24hrs, 1hr before)
- SMS/Email reminders sent to patients
- Calendar view with patient details
- Appointment history and tracking

### 🔔 Notifications
- Email reminders for dentist
- SMS notifications to patients
- Custom reminder scheduling
- Appointment confirmation system

### 🔒 Security & Privacy
- Patient data encryption
- HIPAA-compliant design
- Role-based access control
- Audit logs and activity tracking

## Tech Stack

### Backend
- **Node.js** with Express.js
- **MongoDB** for patient and appointment data
- **JWT** for authentication
- **Nodemailer** and **Twilio** for notifications

### Frontend
- **React** with TypeScript
- **Tailwind CSS** for styling
- **React Query** for data fetching
- **React Calendar** for appointment scheduling
- **Multer** for file uploads

### Infrastructure
- **AWS S3** or **Cloudinary** for image storage
- **Firebase** for real-time notifications (optional)
- **Vercel/Netlify** for deployment

## Project Structure

```
KidDent/
├── backend/              # Node.js/Express API
│   ├── models/           # Database schemas
│   ├── controllers/       # Route handlers
│   ├── routes/           # API endpoints
│   ├── middleware/       # Auth, validation
│   ├── services/         # Business logic
│   └── config/           # Configuration files
├── frontend/             # React application
│   ├── src/
│   │   ├── components/   # Reusable UI components
│   │   ├── pages/        # Page components
│   │   ├── hooks/        # Custom React hooks
│   │   ├── services/     # API calls
│   │   └── styles/       # CSS/Tailwind
│   └── public/           # Static assets
├── database/             # Database migrations
├── docs/                 # Documentation
└── docker-compose.yml    # Local development setup

```

## Installation & Setup

### Prerequisites
- Node.js v16+
- MongoDB installed or MongoDB Atlas account
- Twilio account (for SMS)
- Gmail account (for email)

### Backend Setup
```bash
cd backend
npm install
cp .env.example .env
# Configure environment variables
npm run dev
```

### Frontend Setup
```bash
cd frontend
npm install
npm start
```

## Environment Variables

Create `.env` files in both backend and frontend directories with:

**Backend (.env)**
```
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
TWILIO_ACCOUNT_SID=your_twilio_sid
TWILIO_AUTH_TOKEN=your_twilio_token
TWILIO_PHONE=your_twilio_phone_number
EMAIL_USER=your_gmail_address
EMAIL_PASSWORD=your_gmail_app_password
AWS_ACCESS_KEY=your_aws_key
AWS_SECRET_KEY=your_aws_secret
AWS_S3_BUCKET=your_bucket_name
```

## API Endpoints

### Patient Routes
- `POST /api/patients` - Create new patient
- `GET /api/patients` - List all patients
- `GET /api/patients/:id` - Get patient details
- `PUT /api/patients/:id` - Update patient
- `DELETE /api/patients/:id` - Delete patient

### Appointment Routes
- `POST /api/appointments` - Schedule appointment
- `GET /api/appointments` - List appointments
- `PUT /api/appointments/:id` - Update appointment
- `DELETE /api/appointments/:id` - Cancel appointment
- `POST /api/appointments/:id/send-reminder` - Send reminder

### Media Routes
- `POST /api/patients/:id/upload-image` - Upload image/X-ray
- `GET /api/patients/:id/images` - Get patient images
- `DELETE /api/patients/:id/images/:imageId` - Delete image

### Notification Routes
- `POST /api/notifications/send-email` - Send email
- `POST /api/notifications/send-sms` - Send SMS

## Usage

1. **Register/Login** to the platform
2. **Add Patient** - Enter patient demographics and medical history
3. **Schedule Appointment** - Create appointment with automatic reminders
4. **Document Procedure** - Add pre-op, during, post-op notes
5. **Upload Media** - Attach photographs and X-rays
6. **Receive Reminders** - Dentist and patient get notifications
7. **View History** - Access all past records anytime

## Contributing

1. Create a feature branch (`git checkout -b feature/AmazingFeature`)
2. Commit changes (`git commit -m 'Add AmazingFeature'`)
3. Push to branch (`git push origin feature/AmazingFeature`)
4. Open a Pull Request

## License

This project is licensed under the MIT License - see LICENSE file for details

## Support

For issues, feature requests, or questions, please open an issue on GitHub.

---

**Built for pediatric dental professionals by developers who care about streamlined patient management.**
