# JobTrackly

JobTrackly is a full-stack job application tracking platform built with React and TypeScript.

It allows users to organize their job search, manage applications, track interview progress, monitor application statuses, and view useful statistics from one responsive dashboard.

The project was built as a portfolio project to strengthen my frontend and full-stack development skills while practicing authentication, API integration, accessibility, performance optimization, deployment, and production debugging.

## Live App

https://jobtrackly.app

The app also includes a **Continue as Guest** option so visitors can explore JobTrackly without creating an account.

Guest mode uses a dedicated demo account with sample application data and allows visitors to test the main CRUD features of the application.

## Features

- User registration
- Email verification
- User login and logout
- Password reset flow
- Continue as Guest mode
- Demo account with sample application data
- Protected application routes
- Add new job applications
- Edit existing applications
- Delete applications
- View application details
- Track application status:
  - Applied
  - Interview
  - Offer
  - Rejected
- Search applications by company or role
- Filter applications by status
- Dashboard statistics
- Applications-over-time chart
- Status distribution chart
- Interviews page automatically derived from applications with an `Interview` status
- Recent applications section
- Light and dark mode
- Theme preference saved locally
- Settings page
- Clear application data with confirmation modal
- Responsive navigation for desktop, tablet, and mobile
- Keyboard-accessible dialogs
- Escape key support for closing dialogs
- Accessible form labels and controls

## Tech Stack

### Frontend

- React
- TypeScript
- Vite
- React Router
- Recharts
- Lucide React
- CSS

### Backend

- Node.js
- Express
- TypeScript
- PostgreSQL
- JWT
- bcrypt
- Cookie Parser
- CORS
- Helmet
- express-rate-limit
- Resend

### Hosting

- Netlify — frontend
- Render — backend
- Neon — PostgreSQL database
- Cloudflare — domain and DNS
- Resend — transactional email

## Production Architecture

```text
React + TypeScript Frontend
https://jobtrackly.app
        ↓
Node.js + Express API
https://api.jobtrackly.app
        ↓
PostgreSQL Database
Neon
```

## Project Structure

```text
job-tracker/
├── public/
├── src/
│   ├── assets/
│   ├── components/
│   ├── pages/
│   ├── services/
│   ├── styles/
│   ├── types/
│   ├── App.tsx
│   └── main.tsx
├── index.html
├── package.json
└── vite.config.ts
```

The project separates UI, API logic, styles, and TypeScript types to keep the application easier to maintain.

## How It Works

JobTrackly uses React state for the current UI state while application data is stored permanently in PostgreSQL through the backend API.

For example:

```text
User updates an application
        ↓
React sends an API request
        ↓
Express validates the authenticated user
        ↓
PostgreSQL application is updated
        ↓
Frontend state refreshes
        ↓
Dashboard statistics and charts update
```

Authentication is handled using JWT tokens stored in HTTP-only cookies.

Protected requests include credentials so authenticated users can securely access their own application data.

## Guest Mode

JobTrackly includes a dedicated guest mode for recruiters and visitors who want to explore the project without creating an account.

Selecting **Continue as Guest**:

```text
Continue as Guest
        ↓
POST /api/auth/guest
        ↓
Backend authenticates dedicated demo account
        ↓
Secure HTTP-only cookie is created
        ↓
Sample application data is loaded
        ↓
Visitor can explore the dashboard and CRUD features
```

The demo account is isolated from normal user accounts.

## Getting Started

Clone the frontend repository:

```bash
git clone <repository-url>
```

Move into the project directory:

```bash
cd job-tracker
```

Install dependencies:

```bash
npm install
```

Create a local `.env` file:

```env
VITE_API_URL=http://localhost:5000
```

Start the development server:

```bash
npm run dev
```

The frontend runs locally on:

```text
http://localhost:5173
```

Create a production build:

```bash
npm run build
```

Preview the production build:

```bash
npm run preview
```

## Production Environment

The deployed frontend uses:

```env
VITE_API_URL=https://api.jobtrackly.app
```

The production environment variable is configured directly in Netlify.

No backend secrets are stored in the frontend.

## Security

The application uses several production security measures:

- HTTP-only authentication cookies
- Secure cookies in production
- JWT authentication
- Protected API routes
- CORS restricted to the production frontend
- Password hashing with bcrypt
- Helmet security headers
- API rate limiting
- Environment variables for sensitive configuration
- PostgreSQL parameterized queries

## Email Verification

New accounts are verified using a six-digit verification code sent through Resend.

Production emails are sent from the verified JobTrackly domain:

```text
noreply@jobtrackly.app
```

## Performance and Accessibility

JobTrackly was tested using Google Lighthouse on the production build.

The project was developed with attention to:

- Performance
- Accessibility
- SEO
- Responsive design
- Semantic HTML
- Keyboard navigation
- Accessible dialogs
- Production security
- Reduced unnecessary UI complexity

Recent Lighthouse testing reached:

| Category | Score |
| --- | ---: |
| Performance | 89–99 |
| Accessibility | 100 |
| Best Practices | 100 |
| SEO | 100 |

Performance may vary depending on device, network conditions, and Lighthouse runs.

## Responsive Design

JobTrackly is designed and tested across:

- Desktop
- Tablet
- Mobile

The application includes responsive:

- Navigation
- Dashboard statistics
- Charts
- Application cards
- Forms
- Authentication pages
- Modal dialogs
- Guest mode

## Deployment

The production frontend is deployed on Netlify:

https://jobtrackly.app

The backend API is deployed on Render:

https://api.jobtrackly.app

PostgreSQL is hosted using Neon.

The custom domain and DNS are managed using Cloudflare.

## What I Learned

Building JobTrackly helped me practice and better understand:

- React component architecture
- TypeScript
- Shared state management
- Props and callbacks
- Conditional rendering
- React Router
- API integration
- REST APIs
- Node.js and Express
- PostgreSQL
- JWT authentication
- HTTP-only cookies
- Cross-origin authentication
- Guest/demo account architecture
- Environment variables
- CORS
- Password hashing
- Email verification
- Responsive design
- Accessibility
- Lighthouse testing
- Production deployment
- DNS and custom domains
- Debugging production issues
- Frontend/backend/database integration

## Project Status

JobTrackly is deployed and fully functional.

Implemented:

- Full-stack architecture
- Authentication
- Email verification
- Password reset
- Guest mode
- PostgreSQL integration
- Protected routes
- Application CRUD
- Responsive design
- Dark mode
- Analytics and charts
- Custom production domains
- Production deployment
- Mobile and desktop testing

## Related Repository

The JobTrackly backend contains the Express API, authentication logic, PostgreSQL integration, email verification, and production server configuration.

Backend API:

https://api.jobtrackly.app

## Author

**Carl Amiel Balita**

Web Developer focused on React, TypeScript, Node.js, Express, and PostgreSQL.