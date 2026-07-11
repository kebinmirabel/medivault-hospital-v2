# MediVault Hospital Client Portal

This is the hospital-facing web client for MediVault, a secure platform for healthcare staff to access, request, and manage patient medical records. Built with React and Vite, it integrates with Supabase for authentication and data storage.

## Features

- **Secure Login:** Only registered healthcare staff can access the portal.
- **Dashboard:** View hospital stats, recent actions, and quick navigation.
- **Patient Data Request:** Search for patients and request access to their records via OTP verification.
- **Accepted Requests:** View and search patients whose data access has been approved.
- **Patient Detail & Medical Records:** View patient history, add/update/delete medical records, and assign doctors.
- **Emergency Override:** Level 3 staff can access patient data in emergencies with audit logging.
- **Audit Logging:** All actions are logged for compliance and traceability.

## Tech Stack

- **Frontend:** React 19, Vite
- **Routing:** React Router DOM
- **State Management:** React Hooks
- **Backend:** Supabase (PostgreSQL, Auth)
- **Deployment:** Vercel

## Getting Started

### Prerequisites
- Node.js (v18+ recommended)
- Supabase project (with required tables)
- Vercel account (for deployment)

### Installation
1. Clone the repo:
   ```sh
   git clone <repo-url>
   cd medivault-hospital
   ```
2. Install dependencies:
   ```sh
   npm install
   ```
3. Configure environment variables:
   - Copy `.env.example` to `.env` and set `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY`.

### Running Locally
```sh
npm run dev
```
Visit [http://localhost:5173](http://localhost:5173) in your browser.

### Building for Production
```sh
npm run build
```

### Linting
```sh
npm run lint
```

## Project Structure

- `src/`
  - `App.jsx` — Main app routes
  - `pages/` — Page components (Dashboard, Login, Requests, etc.)
  - `components/` — Shared UI components (e.g., ProtectedRoute)
  - `lib/` — Supabase client, API functions, hooks
  - `css/` — Component and global styles
  - `assets/` — Static assets

## Authentication & Authorization
- Uses Supabase Auth for login.
- Only users in `healthcare_staff_tbl` can access protected routes.
- `HospitalProtectedRoute` ensures only authenticated staff can access sensitive pages.

## Patient Data Request Flow
1. Staff searches for a patient and requests data.
2. Patient provides OTP to staff for verification.
3. On OTP verification, access is granted and logged.
4. Emergency override available for Level 3 staff (with justification and audit log).

## Audit Logging
All actions (requests, access, record changes, overrides) are logged in the `audit_logs` table for compliance.

## Deployment
- Deploy on Vercel using the included `vercel.json` for SPA routing.
- Ensure environment variables are set in Vercel dashboard.

## Contributing
Pull requests are welcome! Please lint and test your code before submitting.

## License
[MIT](LICENSE)
