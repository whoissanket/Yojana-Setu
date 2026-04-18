YojanaSetu - Production-Grade Government Information Portal
A comprehensive platform to track government schemes, tenders, and recruitments across India with automated data crawling and admin moderation.

🚀 Features
Automated Data Pipeline: Crawlers for .gov websites with state-based data collection
Admin Dashboard: Secure moderation system with approval workflow
Public API: Clean REST API serving only approved data
Real-time Updates: Scheduled crawlers running every 12 hours
PostgreSQL Database: Production-grade database with Supabase
JWT Authentication: Secure admin authentication
Audit Logging: Complete trail of all admin actions
📋 Tech Stack
Backend: Node.js, Express.js
Database: PostgreSQL (Supabase)
Authentication: JWT, bcrypt
Crawlers: axios, cheerio, node-cron
Logging: Winston
Frontend: Vanilla HTML/CSS/JS
🛠️ Installation
Prerequisites
Node.js (v16+)
PostgreSQL database (Supabase account)
npm or yarn
Setup
Clone the repository

git clone <repository-url>
cd YojanaSetu
Install dependencies

npm install
Configure environment variables

cp .env.example .env
Edit .env and add your database credentials:

DATABASE_URL=postgresql://postgres:[YOUR-PASSWORD]@db.kjgdjydzjknyrwsvpgvy.supabase.co:5432/postgres
JWT_SECRET=your-super-secret-jwt-key
Run database migration

npm run migrate
This creates all tables and a default admin account:

Email: admin@yojanasetu.gov.in
Password: admin123
⚠️ Change this password immediately after first login!

Start the server

npm start
For development with auto-reload:

npm run dev
🎯 Usage
Public Portal
Visit: http://localhost:3000
Browse approved schemes, tenders, and recruitments
Filter by state, search, and sort
Admin Dashboard
Visit: http://localhost:3000/admin
Login with admin credentials
Review pending crawled data
Approve/reject entries
Trigger manual crawls
View audit logs
API Endpoints
Public API (/api)

GET /api/schemes - Get all approved schemes
GET /api/tenders - Get all approved tenders
GET /api/recruitments - Get all approved recruitments
GET /api/stats - Get statistics
Admin API (/api/admin) - Requires JWT token

POST /api/admin/login - Admin login
GET /api/admin/pending - Get pending reviews
POST /api/admin/pending/:id/approve - Approve item
POST /api/admin/pending/:id/reject - Reject item
POST /api/admin/crawler/trigger - Trigger crawler
GET /api/admin/logs - Get audit logs
🤖 Crawler System
How It Works
Scheduled Execution: Crawlers run automatically every 12 hours
State-Based: Each crawler iterates through all Indian states
Data Normalization: Raw HTML/JSON is parsed and standardized
Staging: Data is stored in crawl_results table (pending status)
Admin Review: Admins review, edit, and approve/reject
Publication: Approved data moves to public tables
Manual Trigger
From admin dashboard:

Go to "Crawlers" tab
Click "Run" next to desired source
Monitor progress in "Recent Crawl Jobs"
Adding New Sources
INSERT INTO sources (name, url, type, is_active)
VALUES ('Source Name', 'https://example.gov.in/', 'scheme', true);
📁 Project Structure
YojanaSetu/
├── migrations/          # Database migrations
├── scripts/             # Helper scripts
├── src/
│   ├── admin/           # Admin dashboard UI
│   ├── config/          # Configuration files
│   ├── controllers/     # API controllers
│   │   ├── admin/       # Admin controllers
│   │   └── public/      # Public controllers
│   ├── middleware/      # Express middleware
│   ├── models/          # Database models
│   ├── public/          # Public frontend
│   ├── routes/          # API routes
│   ├── services/        # Business logic
│   │   └── crawlers/    # Crawler implementations
│   └── server.js        # Entry point
├── logs/                # Application logs
├── .env                 # Environment variables
└── package.json
🔒 Security
JWT-based authentication
Password hashing with bcrypt (10 rounds)
Rate limiting on public API (100 req/15min)
Stricter rate limiting on login (5 attempts/15min)
SQL injection prevention (parameterized queries)
CORS enabled
Audit logging for all admin actions
🚀 Deployment
Render / Railway / Heroku
Connect your GitHub repository
Set environment variables:
DATABASE_URL
JWT_SECRET
NODE_ENV=production
Build command: npm install
Start command: npm start
Run migration: npm run migrate (one-time)
Manual Server
# Install PM2
npm install -g pm2

# Start application
pm2 start src/server.js --name yojanasetu

# View logs
pm2 logs yojanasetu

# Restart
pm2 restart yojanasetu
📊 Database Schema
schemes - Approved government schemes
tenders - Approved tenders
recruitments - Approved recruitments
sources - Crawler source configurations
crawl_jobs - Crawler execution history
crawl_results - Pending scraped data
admins - Admin users
audit_logs - Admin action history
🛠️ Scripts
npm start          # Start production server
npm run dev        # Start development server with nodemon
npm run migrate    # Run database migration
npm run create-admin  # Create new admin user
📝 License
MIT

👥 Support
For issues and questions, please open an issue on GitHub.

Built with ❤️ for transparent governance
