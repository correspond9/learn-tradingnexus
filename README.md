# Learn Trading Nexus Pro - Separate Repository

## Overview
This is the **learn.tradingnexus.pro** subdomain - a dedicated Next.js application for pre-registration and educational content related to the Trading Nexus platform.

## Separation from Main Repository
As of March 2026, this learning portal has been separated from the main Trading Nexus repository to:
- Reduce complexity and deployment burden on the main application
- Maintain focus: Main app handles trading functionality, Learn app handles education
- Enable independent scaling for the learning portal
- Simplify CI/CD pipelines for both applications

## Integration with Main App

### Registration API Integration
The pre-registration form on this subdomain connects to the **main Trading Nexus backend** API:

- **Endpoint**: `POST /auth/portal/signup`
- **Backend Repository**: [Trading Nexus Main](https://github.com/correspond9/Trading-nexus-v2)
- **Data Flow**: 
  ```
  User Registration Form (learn.tradingnexus.pro) 
    → Main Backend API (/auth/portal/signup) 
    → PostgreSQL Database (portal_users table)
    → Admin Dashboard (Main App)
  ```

### API Configuration
The backend API URL is configured via environment variables:
```env
NEXT_PUBLIC_API_BASE_URL=https://api.tradingnexus.pro
# Or for local development:
NEXT_PUBLIC_API_BASE_URL=http://localhost:8000
```

**Important**: This URL must point to the main Trading Nexus backend, NOT to this repository.

## Features

This application provides:
- ✅ Pre-registration form for upcoming trading courses
- ✅ Educational landing pages
- ✅ User interest and experience level collection
- ✅ WhatsApp & Email integration for follow-ups
- ✅ Responsive Neo-design UI

## Project Structure

```
learn-tradingnexus-pro/
├── app/                        # Next.js app router
│   ├── page.tsx               # Home/landing page
│   ├── register/
│   │   └── page.tsx           # Pre-registration form
│   └── layout.tsx             # Root layout
├── public/                     # Static assets
├── package.json               # Dependencies
├── next.config.js             # Next.js configuration
├── tailwind.config.js         # Tailwind CSS config
├── tsconfig.json              # TypeScript config
└── docker-compose.yml         # Local Docker setup
```

## Development Setup

### Prerequisites
- Node.js 18+
- npm or yarn

### Installation

```bash
# Clone this repository
git clone https://github.com/correspond9/learn-tradingnexus-pro.git
cd learn-tradingnexus-pro

# Install dependencies
npm install

# Set up environment variables
cp .env.example .env.local

# Edit .env.local and set API endpoint
# NEXT_PUBLIC_API_BASE_URL=https://api.tradingnexus.pro
```

### Running Locally

```bash
# Development server
npm run dev

# Open http://localhost:3000
```

### Building for Production

```bash
npm run build
npm run start
```

## Deployment

### To Coolify (Recommended)

This app is deployed as a separate Docker container in Coolify:

1. **In Coolify Control Panel**:
   - Create new application for `learn.tradingnexus.pro`
   - Subdomain: `learn`
   - Domain: `tradingnexus.pro`
   - Container: This repository

2. **Environment Variables**:
   ```
   NEXT_PUBLIC_API_BASE_URL=https://api.tradingnexus.pro
   NODE_ENV=production
   ```

3. **Build Command**:
   ```
   npm install && npm run build
   ```

4. **Start Command**:
   ```
   npm run start
   ```

### Docker

```bash
# Build image
docker build -t learn-tradingnexus:latest .

# Run container
docker run -p 3000:3000 \
  -e NEXT_PUBLIC_API_BASE_URL=https://api.tradingnexus.pro \
  learn-tradingnexus:latest
```

## Important Links

| Link | URL |
|------|-----|
| Live Portal | https://learn.tradingnexus.pro |
| Main App | https://tradingnexus.pro |
| Main Repository | https://github.com/correspond9/Trading-nexus-v2 |
| API Documentation | https://api.tradingnexus.pro/docs |

## Maintaining the Link

### For Developers
When updating the registration form or learning pages:
1. Ensure the API endpoint in `.env.local` points to the main backend
2. Test form submission against the actual backend
3. Do not hardcode API URLs - always use environment variables

### For DevOps/Deployment
1. When deploying to Coolify, ensure `NEXT_PUBLIC_API_BASE_URL` environment variable is set
2. Verify the backend service is running and accessible
3. Test the registration form after deployment

### For Support/Troubleshooting
If registrations are not appearing in the admin dashboard:
1. Check if `NEXT_PUBLIC_API_BASE_URL` is correctly set
2. Verify network connectivity to main backend API
3. Check backend logs: `/auth/portal/signup` endpoint
4. Verify database: `portal_users` table in main app's database

## Support & Contact

- **Website**: https://tradingnexus.pro
- **Email**: info@tradingnexus.pro
- **WhatsApp**: +91 89289 40525
- **Office**: 13th Floor, Ozone Biz Centre, Mumbai Central, MH 400008

## License

Same as main Trading Nexus repository.

---

**Last Updated**: March 10, 2026  
**Repository Separation Date**: March 10, 2026  
**Version**: 1.0 (Post-Separation)
