# Wanderlush Hotel - Luxury Hotel Reservation System

A full-stack hotel reservation platform with React frontend, Express backend, MongoDB database, and Stripe payment integration. Inspired by the Wanderlush design aesthetic with glassmorphism cards, elegant typography, and sophisticated UI/UX.

## Features

### Public Website
- ✨ **Elegant Homepage** with hero section, featured rooms, amenities showcase, gallery, testimonials, and contact form
- 🏨 **Room Browsing** with detailed room pages, image galleries, amenities, and pricing
- 📅 **Real-time Availability Checking** that validates dates against existing reservations
- 💳 **Secure Stripe Checkout** integration with payment confirmation
- 📧 **Booking Confirmation** page with detailed reservation information
- 🌓 **Dark Mode Support** throughout the entire application
- 📱 **Fully Responsive** design optimized for mobile, tablet, and desktop

### Admin Panel
- 🔐 **Secure JWT Authentication** for admin access
- 📊 **Reservation Management** dashboard with filtering, search, and status updates
- 📈 **CSV Export** functionality for reporting and analytics
- 🏢 **Room Management** (CRUD operations) for hotel inventory
- 📝 **Reservation Status Tracking** (pending, confirmed, checked-in, completed, cancelled)

## Tech Stack

**Frontend:**
- React with TypeScript
- Wouter for routing
- TanStack Query for data fetching
- Tailwind CSS for styling
- Shadcn UI components
- Stripe.js for payments

**Backend:**
- Node.js + Express
- MongoDB with Mongoose ODM
- JWT authentication
- Stripe Node SDK
- bcryptjs for password hashing

## Environment Variables

Create a `.env` file or add these to your Replit Secrets:

```env
# MongoDB Atlas Connection
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/hotel-db?retryWrites=true&w=majority

# JWT Secret (any long random string)
JWT_SECRET=your_super_secret_jwt_key_change_this

# Stripe Keys
STRIPE_SECRET_KEY=sk_test_...
VITE_STRIPE_PUBLIC_KEY=pk_test_...
STRIPE_WEBHOOK_SECRET=whsec_...

# Application URLs
CLIENT_BASE_URL=https://your-replit-url.repl.co
```

## MongoDB Atlas Setup

⚠️ **IMPORTANT:** You need to configure MongoDB Atlas IP whitelist before the app will work.

1. Go to https://cloud.mongodb.com/
2. Navigate to "Network Access" → "Add IP Address"
3. Click "Allow Access from Anywhere" and add `0.0.0.0/0`
4. Wait 1-2 minutes for changes to propagate

See [MONGODB_SETUP.md](./MONGODB_SETUP.md) for detailed instructions.

## Getting Started

### 1. Install Dependencies

```bash
npm install
```

### 2. Set Environment Variables

Add all required environment variables to Replit Secrets or create a `.env` file.

### 3. Seed the Database

After configuring MongoDB Atlas, populate the database with sample data:

```bash
npx tsx server/scripts/seed.ts
```

This creates:
- 5 sample hotel rooms with images and pricing
- Admin user: `admin@example.com` / `Admin123!`
- 2 sample reservations

### 4. Start the Development Server

```bash
npm run dev
```

The application will be available at `http://localhost:5000`

## Admin Access

**Default Admin Credentials:**
- Email: `admin@example.com`
- Password: `Admin123!`

⚠️ **Please change the admin password after first login!**

Access the admin panel at `/admin/login` (not yet implemented in UI, coming in next phase)

## Stripe Configuration

### Get Stripe API Keys

1. Create a Stripe account at https://stripe.com
2. Get your test keys from https://dashboard.stripe.com/test/apikeys
3. Add `STRIPE_SECRET_KEY` and `VITE_STRIPE_PUBLIC_KEY` to your environment variables

### Configure Webhook

For payment confirmation to work automatically:

1. Go to https://dashboard.stripe.com/test/webhooks
2. Click "Add endpoint"
3. Enter your webhook URL: `https://your-replit-url.repl.co/api/webhooks/stripe`
4. Select events: `checkout.session.completed`
5. Copy the webhook signing secret and add it as `STRIPE_WEBHOOK_SECRET`

## API Endpoints

### Public Routes

- `GET /api/rooms` - Get all rooms (with optional filters)
- `GET /api/rooms/:slug` - Get room by slug
- `POST /api/availability/check` - Check room availability
- `POST /api/reservations/create-intent` - Create Stripe checkout session
- `GET /api/reservations/session/:sessionId` - Get reservation by Stripe session ID

### Admin Routes (Require JWT Token)

- `POST /api/admin/login` - Admin login
- `GET /api/admin/reservations` - List all reservations
- `GET /api/admin/reservations/:id` - Get reservation details
- `PATCH /api/admin/reservations/:id` - Update reservation status
- `GET /api/admin/reports` - Export reservations as CSV
- `POST /api/admin/rooms` - Create new room
- `PATCH /api/admin/rooms/:id` - Update room
- `DELETE /api/admin/rooms/:id` - Delete room

## Deployment on Replit

1. Fork or import this repository on Replit
2. Add all environment variables to Replit Secrets
3. Configure MongoDB Atlas IP whitelist (see above)
4. Run the seed script to populate data
5. The app will automatically deploy and be accessible via your Replit URL

## Project Structure

```
├── client/                 # React frontend
│   ├── src/
│   │   ├── components/     # Reusable UI components
│   │   ├── pages/          # Page components
│   │   ├── lib/            # Utilities and API client
│   │   └── App.tsx         # Main app component
│   └── index.html
├── server/                 # Express backend
│   ├── config/             # Database configuration
│   ├── controllers/        # Route controllers
│   ├── middleware/         # Auth middleware
│   ├── models/             # Mongoose schemas
│   ├── scripts/            # Database seed script
│   ├── utils/              # Helper functions
│   └── routes.ts           # API routes
├── attached_assets/        # Generated images
└── README.md
```

## Features Roadmap

### Phase 1 (Current) ✅
- Public website with room browsing and booking
- Stripe payment integration
- Backend API with MongoDB
- Admin authentication
- Basic admin reservation management

### Phase 2 (Next)
- Admin panel UI
- Email notifications via SendGrid
- Advanced date picker with visual availability
- Multi-room booking support
- Refund processing

### Phase 3 (Future)
- Guest dashboard for viewing reservations
- Review and rating system
- Promotional codes and discounts
- Advanced analytics dashboard
- Mobile app

## Testing with Stripe

Use Stripe's test card numbers:

- **Success:** `4242 4242 4242 4242`
- **Decline:** `4000 0000 0000 0002`
- **3D Secure:** `4000 0027 6000 3184`

Use any future expiry date, any 3-digit CVC, and any postal code.

## Troubleshooting

### MongoDB Connection Errors

If you see "Could not connect to any servers in your MongoDB Atlas cluster":
1. Check your `MONGODB_URI` is correct
2. Verify IP whitelist in MongoDB Atlas Network Access
3. Ensure your MongoDB cluster is active (not paused)

### Stripe Webhook Not Working

1. Verify `STRIPE_WEBHOOK_SECRET` is set correctly
2. Check webhook endpoint URL in Stripe dashboard
3. Ensure webhook is listening for `checkout.session.completed` events

### Application Not Starting

1. Check all environment variables are set
2. Run `npm install` to ensure dependencies are installed
3. Check logs for specific error messages

## Support

For issues or questions:
1. Check the troubleshooting section above
2. Review the MongoDB and Stripe setup guides
3. Check server logs for error messages

## License

MIT License - feel free to use this project for your own hotel booking platform!
