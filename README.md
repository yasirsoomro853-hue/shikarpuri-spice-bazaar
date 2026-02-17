# Shikarpuri Spice Bazaar - E-Commerce Website

A premium e-commerce website for traditional Pakistani pickles, spices, and food products.

## Features

- 🛒 **E-Commerce Store** - Product catalog, categories, shopping cart, checkout
- 📦 **Inventory Management** - Stock tracking, low stock alerts, purchase management
- 💳 **Payment Integration** - JazzCash, EasyPaisa, Bank Transfer, COD support
- 📱 **WhatsApp Integration** - Quick actions, messaging, FAQ bot
- 📊 **Admin Dashboard** - Analytics, order management, customer insights
- 🎨 **Premium Theme** - Modern UI with glass morphism, animations, gradients
- 🌙 **Dark Mode** - Full dark mode support
- 📱 **Responsive** - Mobile-first design

## Tech Stack

- **Framework**: Next.js 16 with App Router
- **Language**: TypeScript 5
- **Database**: Prisma ORM with SQLite
- **Styling**: Tailwind CSS 4 + shadcn/ui
- **Animations**: Framer Motion
- **Auth**: NextAuth.js v4

## Deployment on Vercel

### 1. Download the Project
Download the complete project from the Admin Dashboard using the "Download for Vercel" button.

### 2. Extract the Files
```bash
tar -xzf shikarpuri-spice-bazaar-*.tar.gz
cd shikarpuri-spice-bazaar
```

### 3. Set Environment Variables
Create a `.env` file or set these in Vercel dashboard:
```env
NEXTAUTH_URL=https://your-domain.vercel.app
NEXTAUTH_SECRET=your-random-secret-key-min-32-chars
```

### 4. Deploy to Vercel
```bash
# Install Vercel CLI
npm i -g vercel

# Login to Vercel
vercel login

# Deploy
vercel --prod
```

### 5. Configure Environment in Vercel
1. Go to your project settings in Vercel dashboard
2. Navigate to Environment Variables
3. Add:
   - `NEXTAUTH_URL` - Your production URL
   - `NEXTAUTH_SECRET` - Random string (min 32 characters)

Generate a secret: `openssl rand -base64 32`

## Default Admin Credentials

After first deployment, visit `/admin/login` and click "Create Admin Account" to set up the default admin.

**Default credentials:**
- Username: `admin`
- Password: (auto-generated, shown once)

⚠️ **Important**: Change these credentials immediately after first login!

## Project Structure

```
├── prisma/
│   └── schema.prisma      # Database schema
├── public/
│   └── images/            # Static images
├── src/
│   ├── app/
│   │   ├── api/           # API routes
│   │   ├── admin/         # Admin pages
│   │   └── page.tsx       # Homepage
│   ├── components/
│   │   ├── admin/         # Admin components
│   │   ├── store/         # Store components
│   │   └── ui/            # UI components
│   └── lib/               # Utilities
├── vercel.json            # Vercel config
└── package.json
```

## Configuration

### Site Settings
Configure in Admin > Settings:
- Site name and description
- Contact information
- Delivery charges
- Social media links

### Payment Settings
Configure in Admin > Payments:
- JazzCash account details
- EasyPaisa account details
- Bank transfer details
- COD availability
- Advance payment percentage

### Delivery Zones
- **Karachi**: Fixed delivery charges, COD available
- **Other Cities**: Courier charges apply, 50% advance required

## Support

For issues or feature requests, please contact the development team.

---

© 2024 Shikarpuri Spice Bazaar. All rights reserved.
