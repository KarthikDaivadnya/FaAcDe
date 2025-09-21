# Fake Account Detector

A full-stack application for detecting fake social media accounts using machine learning with GAN (Generative Adversarial Network) technology.

## Features

- Secure user authentication system with JWT tokens
- Advanced GAN-based fake account detection algorithm
- Detailed account analysis with confidence scores and risk metrics
- Report generation and management with PostgreSQL storage
- Responsive UI with React and Tailwind CSS
- Docker containerization for easy deployment
- RESTful API with Django REST Framework

## Tech Stack

### Frontend
- React.js 18
- React Router for navigation
- Tailwind CSS for styling
- Axios for API communication
- Context API for state management

### Backend
- Django 4.2
- Django REST Framework
- PostgreSQL database
- JWT authentication
- Custom user model

### Machine Learning
- TensorFlow for GAN model
- NumPy for data processing
- Scikit-learn for preprocessing

### DevOps
- Docker & Docker Compose
- PostgreSQL database
- Nginx for frontend serving

## Getting Started

### Prerequisites
- Docker and Docker Compose
- Git

### Installation

#### Using Docker (Recommended)

1. Clone the repository:
\`\`\`bash
git clone <repository-url>
cd fake-account-detector
\`\`\`

2. Start the application using Docker Compose:
\`\`\`bash
docker-compose up -d
\`\`\`

3. The application will be available at:
   - Frontend: http://localhost:3000
   - Backend API: http://localhost:8000
   - Database: localhost:5432

4. Create a superuser (optional):
\`\`\`bash
docker-compose exec backend python manage.py createsuperuser
\`\`\`

#### Manual Setup

1. Clone the repository:
\`\`\`bash
git clone <repository-url>
cd fake-account-detector
\`\`\`

2. Set up the backend:
\`\`\`bash
cd backend
pip install -r requirements.txt
cp .env.example .env
# Edit .env with your database settings
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
\`\`\`

3. Set up the frontend:
\`\`\`bash
cd frontend
npm install
npm start
\`\`\`

4. Set up PostgreSQL database and update the connection settings in backend/.env

## Usage

1. Register a new account or login with existing credentials
2. Navigate to the Analysis page
3. Enter social media account details for analysis:
   - Account username
   - Platform (Instagram, Twitter, Facebook, TikTok)
   - Followers count
   - Following count
   - Posts count
   - Account age in days
   - Average posts per day
   - Engagement rate (%)
   - Verification status
4. View the analysis results with:
   - Fake/Real classification
   - Confidence score
   - Risk level assessment
   - Detailed metrics
5. Save reports for future reference
6. View and manage saved reports in the Reports section

## API Endpoints

### Authentication
- `POST /api/auth/register/` - Register a new user
- `POST /api/auth/login/` - Login and get authentication token
- `POST /api/auth/token/refresh/` - Refresh JWT token
- `GET /api/auth/profile/` - Get user profile
- `PUT /api/auth/profile/update/` - Update user profile

### Analysis
- `POST /api/analyze/account/` - Analyze a social media account
- `GET /api/analyze/history/` - Get user's analysis history

### Reports
- `GET /api/reports/` - Get all reports for the current user
- `POST /api/reports/create/` - Create a new report
- `GET /api/reports/<report_id>/` - Get a specific report
- `DELETE /api/reports/<report_id>/delete/` - Delete a report

## Machine Learning Model

The application uses a Generative Adversarial Network (GAN) approach for fake account detection. The model analyzes various account features:

- Follower/Following ratio
- Posting frequency patterns
- Engagement rate analysis
- Account age considerations
- Verification status
- Activity patterns

### Features Used
1. **Followers Count** - Number of account followers
2. **Following Count** - Number of accounts being followed
3. **Posts Count** - Total number of posts
4. **Account Age** - Age of the account in days
5. **Average Posts Per Day** - Posting frequency
6. **Engagement Rate** - Interaction rate with posts
7. **Verification Status** - Whether the account is verified

## Development

### Project Structure
\`\`\`
fake-account-detector/
├── backend/
│   ├── fake_detector/          # Django project settings
│   ├── accounts/               # User authentication app
│   ├── analysis/               # Account analysis app
│   ├── reports/                # Report management app
│   ├── ml_models/              # Machine learning models
│   ├── requirements.txt
│   └── Dockerfile
├── frontend/
│   ├── src/
│   │   ├── components/         # React components
│   │   ├── pages/              # Page components
│   │   ├── contexts/           # React contexts
│   │   └── index.js
│   ├── package.json
│   └── Dockerfile
├── docker-compose.yml
└── README.md
\`\`\`

### Running Tests

Backend tests:
\`\`\`bash
docker-compose exec backend python manage.py test
\`\`\`

Frontend tests:
\`\`\`bash
docker-compose exec frontend npm test
\`\`\`

### Environment Variables

Backend (.env):
\`\`\`
SECRET_KEY=your-secret-key-here
DEBUG=True
DB_NAME=fake_detector
DB_USER=postgres
DB_PASSWORD=postgres
DB_HOST=db
DB_PORT=5432
\`\`\`

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Support

For support and questions, please open an issue in the GitHub repository.
