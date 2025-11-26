# QuickStart Guide

Get the Taxi Booking App running in 5 minutes!

## Prerequisites
- Node.js v16+ installed
- Supabase account (free tier works)

## Setup Steps

### 1. Install Dependencies
```bash
npm install
cd client && npm install && cd ..
```

### 2. Configure Supabase

1. Go to [Supabase Dashboard](https://app.supabase.com)
2. Create a new project
3. Navigate to Settings > API
4. Copy your:
   - Project URL
   - Anon/Public Key

### 3. Environment Variables

Create `.env` in root directory:
```env
SUPABASE_URL=your_supabase_project_url
SUPABASE_ANON_KEY=your_supabase_anon_key
PORT=5000
```

Create `client/.env` in client directory:
```env
VITE_API_URL=http://localhost:5000/api
```

### 4. Database Setup

The database tables and sample data are automatically created via Supabase migrations:
- ✅ vehicles table with 4 sample vehicles
- ✅ bookings table for customer bookings
- ✅ admin_users table with default admin
- ✅ Row Level Security enabled

### 5. Run the Application

```bash
npm run dev
```

This starts both:
- Backend API: http://localhost:5000
- Frontend: http://localhost:5173

## Test the Application

### Customer Side
1. Open http://localhost:5173
2. Enter pickup/dropoff locations
3. Enter distance (e.g., 10 km)
4. Select a vehicle
5. Click "Calculate Fare"
6. Click "Proceed to Booking"
7. Fill in customer details
8. Submit booking
9. Note your Reference ID

### Admin Side
1. Go to http://localhost:5173/admin/login
2. Login with:
   - Email: `admin@taxibooking.com`
   - Password: `admin123`
3. View dashboard statistics
4. Click "Manage Bookings" to see all bookings
5. Click "Manage Vehicles" to add/edit vehicles

## Common Issues

### Port Already in Use
If port 5000 is busy, change it in `.env`:
```env
PORT=5001
```

### Database Connection Error
- Verify your Supabase URL and key in `.env`
- Check that your Supabase project is active
- Ensure the migration has been applied

### Build Errors
```bash
rm -rf node_modules client/node_modules
npm install
cd client && npm install
```

## What's Included

✅ Customer booking interface
✅ Distance-based fare calculation
✅ Vehicle fleet management
✅ Admin dashboard with stats
✅ Booking management (CRUD)
✅ Vehicle management (CRUD)
✅ Authentication & protected routes
✅ Input validation
✅ Responsive design
✅ TypeScript throughout
✅ Row Level Security

## Next Steps

1. Change the default admin password
2. Customize vehicle types and rates
3. Add your branding/logo
4. Deploy to production (Vercel, Railway, etc.)
5. Set up production Supabase project

## Production Deployment

### Backend (Railway/Render)
1. Push code to GitHub
2. Connect Railway/Render to your repo
3. Set environment variables
4. Deploy

### Frontend (Vercel/Netlify)
1. Connect Vercel/Netlify to your repo
2. Set root directory to `client`
3. Add environment variable `VITE_API_URL`
4. Deploy

## Support

Check the full README.md for detailed documentation.

Happy Coding! 🚕
