# EMIS - Student Application Portal

A modern, futuristic student registration and application system built with NestJS (Backend) and Next.js (Frontend).

## Features

### Student Application System
- **Multi-step Application Process**: Biodata, Qualifications, Course Selection, Verification, and Submission
- **Document Upload**: Support for KCPE certificates, ID documents, passport photos, and additional qualifications
- **OTP Verification**: Phone and email verification using OTP codes
- **Real-time Validation**: Form validation with immediate feedback
- **Application Tracking**: Unique application numbers and status tracking

### Course Management
- **Course Catalog**: Browse available courses with detailed information
- **Course Types**: Short courses, certificates, diplomas, and degrees
- **Intake Management**: Multiple intake periods (January, May, September)
- **Requirements & Prerequisites**: Clear course requirements and prerequisites

### Admin Dashboard
- **Application Management**: View, review, and manage student applications
- **Status Updates**: Approve, reject, or request additional information
- **Search & Filter**: Advanced filtering and search capabilities
- **Analytics**: Application statistics and insights

## Tech Stack

### Backend
- **NestJS**: Node.js framework for scalable server-side applications
- **MongoDB**: NoSQL database for flexible data storage
- **Mongoose**: MongoDB object modeling for Node.js
- **JWT**: JSON Web Tokens for authentication
- **Nodemailer**: Email service for OTP and notifications
- **Multer**: File upload handling
- **Class Validator**: Validation decorators

### Frontend
- **Next.js 15**: React framework with App Router
- **TypeScript**: Type-safe JavaScript
- **Tailwind CSS**: Utility-first CSS framework
- **Shadcn/ui**: Modern UI component library
- **React Hook Form**: Form handling and validation
- **Lucide React**: Beautiful icons

## Prerequisites

- Node.js 18+ 
- MongoDB
- npm or yarn

## Installation

### Backend Setup

1. Navigate to the backend directory:
```bash
cd backend
```

2. Install dependencies:
```bash
npm install
```

3. Create a `.env` file in the backend directory:
```env
MONGODB_URI=mongodb://localhost:27017/emis
JWT_SECRET=your-jwt-secret-here
JWT_REFRESH_SECRET=your-jwt-refresh-secret-here
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your-email@gmail.com
SMTP_PASS=your-app-password
SMTP_FROM=noreply@emis.com
UPLOAD_PATH=./uploads
```

4. Start the development server:
```bash
npm run start:dev
```

5. Seed the database with sample courses:
```bash
npm run seed
```

### Frontend Setup

1. Navigate to the frontend directory:
```bash
cd frontend
```

2. Install dependencies:
```bash
npm install
```

3. Create a `.env.local` file in the frontend directory:
```env
NEXT_PUBLIC_API_URL=http://localhost:3001
```

4. Start the development server:
```bash
npm run dev
```

## Usage

### Student Application Process

1. **Visit the Application Portal**: Navigate to `http://localhost:3000/apply`
2. **Fill Personal Information**: Complete biodata, address, and contact details
3. **Upload Documents**: Upload required certificates and ID documents
4. **Select Course**: Choose from available courses and preferred intake
5. **Verify Contact**: Verify phone number and email with OTP codes
6. **Submit Application**: Review and submit your application

### Admin Dashboard

1. **Access Admin Panel**: Navigate to `http://localhost:3000/admin`
2. **View Applications**: See all submitted applications with status
3. **Review Applications**: Click on applications to view details
4. **Update Status**: Approve, reject, or request additional information

### Course Management

1. **Browse Courses**: Visit `http://localhost:3000/courses`
2. **Filter Courses**: Use search and filter options
3. **View Details**: Click on courses to see requirements and details

## API Endpoints

### Student Applications
- `POST /student-applications` - Create new application
- `GET /student-applications` - Get all applications (admin)
- `GET /student-applications/:id` - Get application by ID
- `POST /student-applications/send-otp` - Send OTP for verification
- `POST /student-applications/verify-phone-otp` - Verify phone OTP
- `POST /student-applications/verify-email-otp` - Verify email OTP
- `POST /student-applications/:id/submit` - Submit application
- `PATCH /student-applications/:id/status` - Update application status

### Courses
- `GET /courses` - Get all courses
- `GET /courses/:id` - Get course by ID
- `GET /courses/type/:type` - Get courses by type

### File Upload
- `POST /upload/student-documents` - Upload student documents
- `GET /upload/student-documents/:filename` - Get uploaded file

## Database Schema

### Student Application
```typescript
{
  applicationNumber: string;
  fullName: string;
  gender: 'male' | 'female' | 'other';
  dateOfBirth: Date;
  nationality: string;
  address: {
    county: string;
    subCounty: string;
    town: string;
    postalCode?: string;
  };
  contacts: {
    phone: string;
    email: string;
  };
  qualifications: {
    kcpeCertificate: string;
    idDocument: string;
    passportPhoto: string;
    otherQualifications?: string[];
  };
  courseSelection: {
    courseId: string;
    courseName: string;
    preferredIntake: 'january' | 'may' | 'september';
  };
  phoneVerified: boolean;
  emailVerified: boolean;
  status: 'pending_verification' | 'verified' | 'approved' | 'rejected';
  submittedAt?: Date;
  verifiedAt?: Date;
  reviewedAt?: Date;
  reviewNotes?: string;
}
```

### Course
```typescript
{
  courseId: string;
  name: string;
  description: string;
  type: 'short_course' | 'certificate' | 'diploma' | 'degree';
  duration: string;
  requirements: string[];
  availableIntakes: ('january' | 'may' | 'september')[];
  fees: {
    amount: number;
    currency: string;
  };
  isActive: boolean;
  maxStudents?: number;
  prerequisites?: string[];
}
```

## Security Features

- **Input Validation**: Comprehensive validation on both client and server
- **File Upload Security**: File type and size validation
- **OTP Verification**: Secure phone and email verification
- **JWT Authentication**: Secure API endpoints
- **CORS Protection**: Cross-origin resource sharing protection
- **Rate Limiting**: Protection against abuse

## Deployment

### Backend Deployment
1. Build the application: `npm run build`
2. Set up environment variables in production
3. Deploy to your preferred platform (Heroku, AWS, DigitalOcean, etc.)

### Frontend Deployment
1. Build the application: `npm run build`
2. Deploy to Vercel, Netlify, or your preferred platform
3. Update API URLs for production

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## License

This project is licensed under the MIT License.

## Support

For support, email info@emis.ac.ke or create an issue in the repository.
