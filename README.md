# QuickCab - Taxi Booking Web Application

A full-stack taxi booking web application with customer booking interface and admin management panel built using MERN stack (MongoDB/PostgreSQL, Express, React, Node.js) with TypeScript and Supabase.

## Features

### Customer Side
- **Landing Page**: Modern, responsive homepage with service overview
- **Trip Search**: Enter pickup/dropoff locations and distance
- **Distance-based Fare Estimate**: Real-time fare calculation based on vehicle type
- **Vehicle Selection**: Browse available vehicles with different service types
- **Booking Form**: Complete booking with customer information
- **Booking Confirmation**: Receive unique reference ID after successful booking

### Admin Side
- **Secure Login**: Authentication for admin users
- **Dashboard**: View statistics (today's bookings, total bookings, pending/confirmed)
- **Manage Bookings**: View all bookings, update status, delete bookings
- **Manage Vehicles**: Full CRUD operations for vehicle fleet
  - Add/Edit vehicle details (name, service type, rate/km, base fare, capacity)
  - Toggle vehicle status (active/inactive)
  - Delete vehicles

## Tech Stack

### Frontend
- **React 18** with TypeScript
- **React Router** for navigation
- **Vite** for build tooling
- Responsive design with inline CSS

### Backend
- **Node.js** with Express
- **TypeScript** for type safety
- **Supabase** (PostgreSQL) for database
- RESTful API architecture

### Database
- **Supabase PostgreSQL** with Row Level Security (RLS)
- Three main tables:
  - `vehicles`: Store vehicle information
  - `bookings`: Store customer bookings
  - `admin_users`: Store admin credentials

## Project Structure

```
project/
├── client/                 # React frontend
│   ├── src/
│   │   ├── components/    # Reusable components
│   │   ├── config/        # API configuration
│   │   ├── context/       # Auth context
│   │   ├── pages/         # Page components
│   │   │   ├── admin/    # Admin pages
│   │   │   ├── Home.tsx
│   │   │   ├── Booking.tsx
│   │   │   └── BookingSuccess.tsx
│   │   ├── types/         # TypeScript types
│   │   ├── App.tsx
│   │   └── main.tsx
│   └── package.json
├── server/                # Express backend
│   ├── config/           # Database config
│   ├── controllers/      # Route controllers
│   ├── middleware/       # Auth middleware
│   ├── routes/           # API routes
│   ├── types/            # TypeScript types
│   ├── utils/            # Validation utilities
│   └── index.ts
├── package.json
└── tsconfig.json
```

## Installation

### Prerequisites
- Node.js (v16 or higher)
- npm or yarn
- Supabase account

### 1. Clone the repository
```bash
git clone <repository-url>
cd project
```

### 2. Install dependencies
```bash
# Install root dependencies
npm install

# Install client dependencies
cd client
npm install
cd ..
```

### 3. Set up environment variables

Create `.env` file in the root directory:
```env
SUPABASE_URL=your_supabase_url
SUPABASE_ANON_KEY=your_supabase_anon_key
PORT=5000
```

Create `.env` file in the client directory:
```env
VITE_API_URL=http://localhost:5000/api
```

### 4. Database Setup

The database schema is automatically created using Supabase migrations. The schema includes:

- **vehicles** table with fields: id, name, service_type, rate_per_km, base_fare, status, capacity
- **bookings** table with fields: id, reference_id, customer details, locations, fare, vehicle_id, status
- **admin_users** table for admin authentication
- Row Level Security (RLS) policies for secure access
- Sample data (vehicles and default admin user)

### 5. Run the application

#### Development mode (concurrent server + client):
```bash
npm run dev
```

This will start:
- Backend server on `http://localhost:5000`
- Frontend on `http://localhost:5173`

#### Run separately:
```bash
# Terminal 1 - Backend
npm run server

# Terminal 2 - Frontend
npm run client
```

### 6. Build for production
```bash
npm run build
```

## API Endpoints

### Public Endpoints

#### Vehicles
- `GET /api/vehicles` - Get all active vehicles
- `POST /api/vehicles/calculate-fare` - Calculate fare estimate

#### Bookings
- `POST /api/bookings` - Create new booking
- `GET /api/bookings/reference/:reference_id` - Get booking by reference ID

#### Authentication
- `POST /api/auth/login` - Admin login

### Protected Endpoints (Require Authentication)

#### Vehicles
- `GET /api/vehicles/all` - Get all vehicles (including inactive)
- `GET /api/vehicles/:id` - Get vehicle by ID
- `POST /api/vehicles` - Create new vehicle
- `PUT /api/vehicles/:id` - Update vehicle
- `DELETE /api/vehicles/:id` - Delete vehicle

#### Bookings
- `GET /api/bookings` - Get all bookings
- `GET /api/bookings/stats` - Get dashboard statistics
- `PUT /api/bookings/:id/status` - Update booking status
- `DELETE /api/bookings/:id` - Delete booking

## Default Admin Credentials

```
Email: admin@taxibooking.com
Password: admin123
```

**Important**: Change the default password in production!

## Validation

The application includes comprehensive validation:

### Booking Validation
- Customer name (minimum 2 characters)
- Valid email format
- Valid phone number format
- Pickup and dropoff locations (minimum 3 characters)
- Distance must be greater than 0
- Valid vehicle selection
- Booking date required

### Vehicle Validation
- Vehicle name (minimum 2 characters)
- Service type required
- Rate per km (must be positive number)
- Base fare (must be positive number)
- Capacity (minimum 1)

## Security Features

- **Row Level Security (RLS)** on all database tables
- **Protected routes** for admin panel
- **Authentication middleware** for API endpoints
- **Input validation** on both frontend and backend
- **CORS** enabled for cross-origin requests
- **Token-based authentication** for admin users

## Responsive Design

The application is fully responsive and works on:
- Desktop (1200px+)
- Tablet (768px - 1199px)
- Mobile (320px - 767px)

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Development

### Code Style
- TypeScript for type safety
- Modular architecture with separation of concerns
- Clean, maintainable code structure
- Consistent naming conventions

### Key Technologies
- **Frontend**: React, TypeScript, React Router
- **Backend**: Express, TypeScript, Node.js
- **Database**: PostgreSQL (via Supabase)
- **Build Tools**: Vite, tsc
- **Dev Tools**: nodemon, ts-node, concurrently

## Troubleshooting

### Port already in use
If port 5000 or 5173 is already in use, change the port in:
- `.env` (PORT variable for backend)
- Client will automatically use next available port

### Database connection issues
- Verify Supabase credentials in `.env`
- Check that RLS policies are properly configured
- Ensure tables exist in Supabase dashboard

### Build errors
```bash
# Clear node_modules and reinstall
rm -rf node_modules client/node_modules
npm install
cd client && npm install
```

## Future Enhancements

- Real-time booking updates with WebSockets
- Payment integration (Stripe)
- SMS notifications for bookings
- Driver management system
- GPS-based distance calculation
- Booking history for customers
- Advanced analytics dashboard
- Multi-language support

## License

MIT

## Support

For issues or questions, please open an issue in the repository.
