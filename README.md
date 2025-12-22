<img width="1280" height="723" alt="image" src="https://github.com/user-attachments/assets/143cd6ea-e0ae-4081-8754-3051fd1793ec" /># Employee Attendance System
<img width="1280" height="723" alt="image" src="https://github.com/user-attachments/assets/e39d09e3-4167-4228-9411-b5528ebf1d12" />


A comprehensive employee attendance management system built with React, Node.js, and MongoDB.

## Features

### For Employees
- **QR Code Attendance** - Check-in/out using QR codes
- **Personal Dashboard** - View attendance stats and records
- **Leave Requests** - Apply for and track leave applications
- **Attendance History** - View personal attendance logs

### For HR/Managers
- **Employee Management** - Add and manage employees
- **Attendance Tracking** - Monitor all employee attendance
- **Leave Management** - Approve/reject leave requests
- **Reports & Analytics** - Generate attendance reports(Only UI ; Reports & Analytics planned)
- **QR Code Generation** - Create QR codes for attendance

## Tech Stack

### Frontend
- React 18 with TypeScript
- Tailwind CSS for styling
- Context Api for state management
- React Router for navigation
- Lucide React for icons

### Backend
- Node.js with Express
- MongoDB with Mongoose
- JWT authentication
- Bcrypt for password hashing
- Multer for file uploads

## Installation

### Prerequisites
- Node.js (v16 or higher)
- MongoDB
- npm or yarn

### Backend Setup
```bash
cd backend
npm install
cp .env.example .env
# Configure your environment variables
npm start
```

### Frontend Setup
```bash
cd frontend/employee-shift-attendance-tracker
npm install
cp .env.example .env
# Configure your environment variables
npm run dev
```

## Environment Variables

### Backend (.env)
```
PORT=8000
MONGODB_URI=mongodb://localhost:27017/attendance-system
JWT_SECRET=your-jwt-secret
REFRESH_TOKEN_SECRET=your-refresh-token-secret
FRONTEND_URL=http://localhost:3000
```

### Frontend (.env)
```
VITE_API_BASE=http://localhost:8000/api
```

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register HR/Manager
- `POST /api/auth/login` - Login HR/Manager
- `POST /api/auth/employee-login` - Employee login
- `POST /api/auth/refresh` - Refresh token

### Employees
- `GET /api/employees` - Get all employees
- `POST /api/employees` - Add new employee
- `PUT /api/employees/:id` - Update employee
- `DELETE /api/employees/:id` - Delete employee

### Attendance
- `GET /api/attendance/records` - Get attendance records
- `POST /api/attendance/checkin/qr` - QR check-in
- `GET /api/dashboard/stats` - Dashboard statistics

### Leave Management
- `POST /api/leaves/apply` - Apply for leave
- `GET /api/leaves/employee/:id` - Get employee leaves
- `GET /api/leaves/all` - Get all leaves (HR/Manager)
- `PUT /api/leaves/approve/:id` - Approve leave
- `PUT /api/leaves/reject/:id` - Reject leave

### QR Codes
- `POST /api/qr/generate` - Generate QR code
- `GET /api/qr/list` - List QR codes

## User Roles

### Employee
- View personal dashboard
- Mark attendance via QR
- Apply for leaves
- View attendance history

### Manager
- All employee features
- Manage team attendance
- Approve/reject leaves
- View team reports

### HR
- All manager features
- Add/remove employees
- Generate QR codes
- System-wide reports

## Project Structure

```
employee-attendance-system/
├── backend/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── middlewares/
│   └── utils/
└── frontend/
    └── employee-shift-attendance-tracker/
        ├── src/
        │   ├── components/
        │   ├── pages/
        │   ├── auth/
        │   └── api/
        └── public/
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Create a Pull Request

## License

This project is licensed under the MIT License.
