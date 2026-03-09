# MedTrack - Medical Appointment Management System

A cloud-native medical appointment management system built with Flask and AWS (DynamoDB, SNS) that enables seamless appointment booking, diagnosis tracking, and real-time notifications between doctors and patients.

## Features

### 🔐 User Authentication & Role Management
- Separate login/registration for doctors and patients
- Session-based authentication
- Login activity tracking

### 📅 Appointment Management
- Patients can book appointments with doctors
- Doctors can view their scheduled appointments
- Appointment status tracking (Scheduled/Completed)
- Search appointments by date

### 🏥 Doctor Dashboard
- View all patient appointments
- Submit diagnosis and treatment notes
- Update appointment status

### 👤 Patient Dashboard
- Book new appointments
- View appointment history
- Check diagnosis and treatment details

### 🔔 Real-Time Notifications
- AWS SNS integration for appointment notifications
- Email alerts for doctors on new bookings

### 📊 Application Monitoring
- Structured logging for all user activities
- Health check endpoint for AWS deployment monitoring

## Technology Stack

- **Backend:** Flask (Python)
- **Database:** AWS DynamoDB (NoSQL)
- **Notifications:** AWS SNS (Simple Notification Service)
- **Frontend:** HTML5, CSS3, Jinja2 Templates
- **Cloud Platform:** AWS (Amazon Web Services)
- **Session Management:** Flask Sessions
- **Logging:** Python logging module

## AWS Services Used

- **DynamoDB:** Stores user profiles and appointment records
- **SNS:** Sends appointment notifications
- **Region:** ap-south-1 (Mumbai)

## Prerequisites

- Python 3.7+
- AWS Account with proper IAM permissions
- AWS CLI configured with credentials
- DynamoDB tables created:
  - `UsersTable` (Primary Key: email)
  - `AppointmentsTable` (Primary Key: appointment_id)
- SNS Topic created and ARN configured

## Installation

1. Clone the repository:
```bash
git clone https://github.com/pra471/MEDTRACK.git
cd MEDTRACK
```

2. Create a virtual environment:
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. Install dependencies:
```bash
pip install flask boto3
```

4. Configure AWS credentials:
```bash
aws configure
```

5. Update AWS configuration in `app.py`:
   - Set your AWS region
   - Update SNS Topic ARN
   - Verify DynamoDB table names

## Running the Application

### Local Development
```bash
python app.py
```
The application will run on `http://localhost:5000`

### Production Deployment (AWS)
- Deploy to AWS EC2, ECS, or Elastic Beanstalk
- Configure environment variables
- Ensure proper security groups and IAM roles
- Use the `/health` endpoint for load balancer health checks

## Project Structure

```
medtrack-project/
│
├── app.py                          # Main Flask application
├── app.log                         # Application logs
├── static/
│   └── css/
│       └── style.css              # Application styles
├── templates/
│   ├── base.html                  # Base template
│   ├── index.html                 # Home page
│   ├── login.html                 # Login page
│   ├── register.html              # Registration page
│   ├── doctor_dashboard.html      # Doctor dashboard
│   ├── patient_dashboard.html     # Patient dashboard
│   ├── book_appointment.html      # Appointment booking
│   ├── view_appointment_doctor.html
│   ├── view_appointment_patient.html
│   └── search_results.html        # Search results
└── README.md
```

## API Endpoints

- `GET /` - Home page
- `GET/POST /register` - User registration
- `GET/POST /login` - User login
- `GET /logout` - Logout
- `GET /doctor_dashboard` - Doctor dashboard
- `GET /patient_dashboard` - Patient dashboard
- `GET/POST /book_appointment` - Book new appointment
- `GET /view_appointment_doctor` - View doctor's appointments
- `GET /view_appointment_patient` - View patient's appointments
- `POST /search` - Search appointments by date
- `GET /health` - Health check endpoint

## Security Notes

⚠️ **Important:** Before deployment:
- Change the `app.secret_key` in `app.py`
- Use environment variables for sensitive data
- Implement password hashing (currently using plain text)
- Add input validation and sanitization
- Enable HTTPS/SSL in production
- Configure proper AWS IAM policies

## Future Enhancements

- Password encryption using bcrypt
- Email verification for new users
- Appointment cancellation feature
- Doctor availability calendar
- Video consultation integration
- Medical record upload functionality
- Multi-language support
- Mobile responsive design improvements

## License

This project is open source and available under the MIT License.

## Author

Prasanna Thaarepalli

## Support

For issues or questions, please open an issue on GitHub.
