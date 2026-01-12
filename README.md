# FixMyCity - Civic Grievance Redressal Platform

A comprehensive civic engagement platform designed to bridge the gap between citizens and government departments. This platform enables efficient complaint management and resolution tracking for better community services.

## 🚀 Live Demo

Access the live application and its various dashboards here:

- **Home Page:** [https://fix-my-city-sage.vercel.app/](https://fix-my-city-sage.vercel.app/)
- **Complaint Submission:** [https://fix-my-city-sage.vercel.app/complaint/submit](https://fix-my-city-sage.vercel.app/complaint/submit)
- **Citizen Dashboard:** [https://fix-my-city-sage.vercel.app/dashboard/citizen](https://fix-my-city-sage.vercel.app/dashboard/citizen)
- **Admin Dashboard:** [https://fix-my-city-sage.vercel.app/dashboard/admin](https://fix-my-city-sage.vercel.app/dashboard/admin)
- **Super Admin Dashboard:** [https://fix-my-city-sage.vercel.app/dashboard/super-admin](https://fix-my-city-sage.vercel.app/dashboard/super-admin)

## 🔐 Demo Credentials

Use the following credentials to test the different user roles:

### 👤 Citizen
- **Email:** `tejascitizen@gmail.com`
- **Password:** `123456789`

### 🛡️ Super Admin
- **Email:** `tejassuperadmin@gmail.com`
- **Password:** `123456789`

### 🏢 Department Admin (Transportation)
- **Email:** `sd8@gmail.com` (or `tejasadmin@gmail.com`)
- **Password:** `123456789`

---

## 📖 Table of Contents

- [How It Works](#how-it-works)
- [Features](#features)
- [System Architecture](#system-architecture)
- [Tech Stack](#tech-stack)
- [Database Schema](#database-schema)
- [Installation](#installation)
- [API Endpoints](#api-endpoints)
- [User Roles](#user-roles)
- [Deployment](#deployment)

---

## 🔄 How It Works

### For Citizens

1. **Registration & Login**
   - Navigate to the platform and select "Login as Citizen"
   - Register with email and password or login with existing credentials
   - Access your personalized citizen dashboard

2. **Submit a Complaint**
   - Click "Submit New Complaint" from the dashboard
   - Fill in the complaint form with:
     - **Category**: Select from 10 predefined categories (Transportation, Public Works, Water & Sewage, etc.)
     - **Priority Level**: Choose Low, Medium, or High
     - **Location**: Enter address manually or use "Get Current Location" for GPS coordinates
     - **Description**: Provide detailed information about the issue
     - **Photos**: Upload supporting images (optional, drag-and-drop supported)
   - Submit the complaint and receive a unique tracking ID

3. **Track Complaint Status**
   - View all your complaints on the dashboard with real-time status updates
   - Filter complaints by status: All, Pending, Active, or Resolved
   - Click "View Details" on any complaint to see:
     - Full description and images
     - Current status and priority
     - Department assigned
     - Resolution notes (when available)
     - Submission and resolution dates

4. **Receive Updates**
   - Get notified when complaint status changes
   - View remarks added by department administrators
   - See resolution confirmation when issues are fixed

### For Department Administrators

1. **Login & Dashboard Access**
   - Login as Admin and select your department (e.g., Transportation)
   - Access the Admin Dashboard showing:
     - **Summary Cards**: Total Complaints, New, In Progress, Resolved
     - **Performance Metrics**: Resolution Rate, Average Response Time
     - **Priority Complaints**: High-priority items requiring immediate attention

2. **Manage Assigned Complaints**
   - View all complaints assigned to your department
   - Click "View" on any complaint to open the detail modal
   - Review citizen information, complaint details, and location

3. **Update Complaint Status**
   - Use the status dropdown to transition complaints through:
     - **Pending**: Newly assigned, awaiting review
     - **In Progress**: Currently being worked on
     - **Resolved**: Issue fixed, awaiting citizen confirmation
     - **Rejected**: Cannot be addressed (with explanation)
   - Add remarks to document actions taken
   - Communicate resolution details to citizens

4. **Monitor Performance**
   - Track department resolution rate
   - Monitor average response time
   - View growth metrics compared to previous periods

### For Super Administrators

1. **System Overview**
   - Access comprehensive system-wide dashboard
   - Monitor all departments and their performance
   - View system-wide statistics and analytics

2. **Manage Departments**
   - Create new departments
   - Assign categories to departments
   - Activate/deactivate departments
   - Manage department heads and members

3. **User Management**
   - Create new users (Citizens, Admins, Super Admins)
   - Assign roles and permissions
   - Manage user accounts and access levels

4. **Complaint Oversight**
   - View all complaints across all departments
   - Reassign complaints between departments
   - Generate reports and analytics
   - Monitor complaint routing and resolution efficiency

---

## ✨ Features

### For Citizens
- **Easy Complaint Submission**: Submit complaints with photos, location (GPS-enabled), and detailed descriptions
- **Real-Time Tracking**: Track complaint status in real-time with live updates
- **Status Notifications**: Receive updates when complaint status changes
- **Resolution History**: View complete history of all submitted complaints
- **Category-Based Reporting**: Choose from 10 civic issue categories
- **Priority Selection**: Mark complaints as Low, Medium, or High priority
- **Image Upload**: Attach multiple photos as evidence
- **Location Services**: Auto-detect location or manually enter address

### For Department Administrators
- **Assigned Complaints Dashboard**: View all complaints assigned to your department
- **Status Management**: Update complaint status (Pending, In Progress, Resolved, Rejected)
- **Remarks System**: Add internal notes and resolution details
- **Performance Metrics**: Track resolution rate and average response time
- **Priority Filtering**: Focus on high-priority complaints first
- **Citizen Communication**: Provide updates and resolution notes to citizens
- **Department Analytics**: Monitor department performance over time

### For Super Administrators
- **System-Wide Monitoring**: Oversee all departments and complaints
- **Department Management**: Create, edit, and manage departments
- **User Administration**: Create and manage users across all roles
- **Complaint Routing**: Assign and reassign complaints to departments
- **Analytics & Reporting**: Generate system-wide reports and statistics
- **Access Control**: Manage permissions and user roles
- **System Configuration**: Configure categories, priorities, and workflows

### General Platform Features
- **Dark Mode Support**: Toggle between light and dark themes
- **Responsive Design**: Fully responsive UI for desktop, tablet, and mobile
- **Secure Authentication**: JWT-based authentication with refresh tokens
- **Role-Based Access Control**: Different permissions for each user role
- **RESTful API**: Well-structured API endpoints for all operations
- **Image Storage**: Cloud-based image storage via ImageKit
- **Database Indexing**: Optimized queries for fast performance

---

## 🏗️ System Architecture

### Application Structure

FixMyCity is built using **Next.js 13** with the **App Router** architecture, providing server-side rendering, API routes, and optimized performance.

```
project/
├── app/                          # Next.js App Router
│   ├── api/                      # API Routes (Backend)
│   │   ├── auth/                 # Authentication endpoints
│   │   │   ├── login/            # User login
│   │   │   ├── register/         # User registration
│   │   │   ├── refresh/          # Token refresh
│   │   │   └── logout/           # User logout
│   │   ├── complaints/           # Complaint management
│   │   │   ├── route.ts          # GET (all), POST (create)
│   │   │   └── [id]/             # GET, PUT, DELETE (single)
│   │   ├── users/                # User management (Super Admin)
│   │   ├── departments/          # Department management
│   │   ├── admins/               # Admin-specific endpoints
│   │   ├── dashboard/            # Dashboard statistics
│   │   ├── upload/               # Image upload to ImageKit
│   │   └── public/               # Public data endpoints
│   ├── auth/                     # Authentication pages
│   │   ├── role-selection/       # Role selection page
│   │   ├── citizen/              # Citizen login/register
│   │   ├── admin/                # Admin login
│   │   └── super-admin/          # Super Admin login
│   ├── dashboard/                # Dashboard pages
│   │   ├── citizen/              # Citizen dashboard
│   │   ├── admin/                # Admin dashboard
│   │   └── super-admin/          # Super Admin dashboard
│   ├── complaint/                # Complaint pages
│   │   └── submit/               # Complaint submission form
│   ├── page.tsx                  # Landing page
│   ├── layout.tsx                # Root layout
│   └── globals.css               # Global styles
├── components/                   # React components
│   ├── ui/                       # Radix UI components (47 components)
│   ├── navbar.tsx                # Navigation bar
│   ├── theme-provider.tsx        # Dark mode provider
│   └── theme-toggle.tsx          # Theme toggle button
├── lib/                          # Utility libraries
│   ├── models/                   # Mongoose models
│   │   ├── User.ts               # User schema
│   │   ├── Complaint.ts          # Complaint schema
│   │   └── Department.ts         # Department schema
│   ├── auth.ts                   # JWT authentication utilities
│   ├── mongodb.ts                # MongoDB connection
│   ├── imagekit.ts               # ImageKit configuration
│   ├── apiClient.ts              # API client utilities
│   ├── store.ts                  # Redux store
│   └── validations/              # Zod validation schemas
└── package.json                  # Dependencies
```

### Data Flow

```mermaid
graph TD
    A[User Browser] -->|HTTP Request| B[Next.js Frontend]
    B -->|API Call| C[Next.js API Routes]
    C -->|Authenticate| D[JWT Verification]
    D -->|Valid Token| E[Route Handler]
    E -->|Query/Mutation| F[MongoDB Database]
    F -->|Response| E
    E -->|Upload Images| G[ImageKit CDN]
    G -->|Image URL| E
    E -->|JSON Response| B
    B -->|Render UI| A
```

### Authentication Flow

1. **User Login**: User submits credentials to `/api/auth/login`
2. **Password Verification**: Server verifies password using bcryptjs
3. **Token Generation**: Server generates:
   - **Access Token**: Short-lived (15 minutes), sent in response
   - **Refresh Token**: Long-lived (7 days), stored in HTTP-only cookie
4. **Client Storage**: Client stores access token in Redux store
5. **API Requests**: Client sends access token in Authorization header
6. **Token Refresh**: When access token expires, client uses refresh token to get new access token
7. **Logout**: Client calls `/api/auth/logout` to clear refresh token cookie

### Complaint Lifecycle

```mermaid
graph LR
    A[Submitted] --> B[Pending]
    B --> C[In Progress]
    C --> D[Resolved]
    D --> E[Closed]
    C --> F[Rejected]
```

1. **Submitted**: Citizen creates complaint
2. **Pending**: Super Admin assigns to department
3. **In Progress**: Department Admin working on resolution
4. **Resolved**: Issue fixed, awaiting confirmation
5. **Closed**: Citizen confirms resolution
6. **Rejected**: Cannot be addressed (with reason)

---

## 🛠️ Tech Stack

### Frontend
- **Framework**: [Next.js 13.5.1](https://nextjs.org/) - React framework with App Router
- **UI Library**: [React 18.2.0](https://react.dev/) - Component-based UI
- **Language**: [TypeScript 5.2.2](https://www.typescriptlang.org/) - Type-safe JavaScript
- **Styling**: [Tailwind CSS 3.3.3](https://tailwindcss.com/) - Utility-first CSS framework
- **UI Components**: 
  - [Radix UI](https://www.radix-ui.com/) - Accessible component primitives (47 components)
  - [Lucide React](https://lucide.dev/) - Icon library
  - [shadcn/ui](https://ui.shadcn.com/) - Re-usable component collection
- **State Management**: 
  - [Redux Toolkit 2.9.0](https://redux-toolkit.js.org/) - Global state management
  - [React Redux 9.2.0](https://react-redux.js.org/) - React bindings for Redux
- **Forms**: 
  - [React Hook Form 7.53.0](https://react-hook-form.com/) - Form validation
  - [Zod 3.23.8](https://zod.dev/) - Schema validation
  - [@hookform/resolvers 3.9.0](https://github.com/react-hook-form/resolvers) - Validation resolver
- **Date Handling**: [date-fns 3.6.0](https://date-fns.org/) - Date utility library
- **Charts**: [Recharts 2.12.7](https://recharts.org/) - Charting library for analytics
- **Theming**: [next-themes 0.3.0](https://github.com/pacocoursey/next-themes) - Dark mode support
- **Animations**: [tailwindcss-animate 1.0.7](https://github.com/jamiebuilds/tailwindcss-animate) - Animation utilities
- **Carousels**: [embla-carousel-react 8.3.0](https://www.embla-carousel.com/) - Carousel component
- **Notifications**: [Sonner 1.5.0](https://sonner.emilkowal.ski/) - Toast notifications

### Backend
- **Runtime**: [Node.js 18+](https://nodejs.org/) - JavaScript runtime
- **API**: [Next.js API Routes](https://nextjs.org/docs/app/building-your-application/routing/route-handlers) - Serverless API endpoints
- **Database**: [MongoDB](https://www.mongodb.com/) - NoSQL database
- **ODM**: [Mongoose 8.0.3](https://mongoosejs.com/) - MongoDB object modeling
- **Authentication**: 
  - [jsonwebtoken 9.0.2](https://github.com/auth0/node-jsonwebtoken) - JWT token generation/verification
  - [bcryptjs 3.0.2](https://github.com/dcodeIO/bcrypt.js) - Password hashing
- **Image Storage**: [ImageKit 4.1.0](https://imagekit.io/) - Cloud-based image CDN
- **Validation**: [Zod 3.23.8](https://zod.dev/) - Runtime type checking

### Development Tools
- **Linting**: [ESLint 8.49.0](https://eslint.org/) - Code linting
- **CSS Processing**: 
  - [PostCSS 8.4.30](https://postcss.org/) - CSS transformation
  - [Autoprefixer 10.4.15](https://github.com/postcss/autoprefixer) - CSS vendor prefixing
- **Type Definitions**:
  - @types/node, @types/react, @types/react-dom
  - @types/jsonwebtoken

### Utilities
- **Class Management**: 
  - [clsx 2.1.1](https://github.com/lukeed/clsx) - Conditional classNames
  - [tailwind-merge 2.5.2](https://github.com/dcastil/tailwind-merge) - Merge Tailwind classes
  - [class-variance-authority 0.7.0](https://cva.style/) - Component variants
- **Command Menu**: [cmdk 1.0.0](https://cmdk.paco.me/) - Command palette
- **Input Components**: 
  - [input-otp 1.2.4](https://input-otp.rodz.dev/) - OTP input
  - [react-day-picker 8.10.1](https://react-day-picker.js.org/) - Date picker
- **Layout**: [react-resizable-panels 2.1.3](https://github.com/bvaughn/react-resizable-panels) - Resizable panel layouts
- **Drawer**: [vaul 0.9.9](https://vaul.emilkowal.ski/) - Drawer component

---

## 💾 Database Schema

### User Model

```typescript
{
  _id: ObjectId;
  name: string;                    // User's full name
  email: string;                   // Unique email (lowercase)
  password: string;                // Hashed password (bcryptjs, min 6 chars)
  role: 'citizen' | 'admin' | 'super-admin';
  department?: string;             // Required for admins
  phone?: string;                  // Optional contact number
  address?: string;                // Optional address
  isActive: boolean;               // Account status (default: true)
  createdAt: Date;                 // Auto-generated
  updatedAt: Date;                 // Auto-generated
}
```

**Indexes**: None (email has unique constraint)

### Complaint Model

```typescript
{
  _id: ObjectId;
  title: string;                   // Complaint title
  description: string;             // Detailed description
  category: string;                // One of 10 predefined categories
  priority: 'low' | 'medium' | 'high' | 'critical';
  status: 'submitted' | 'in-progress' | 'resolved' | 'closed';
  location: string;                // Address/location description
  coordinates?: {
    latitude: number;              // -90 to 90
    longitude: number;             // -180 to 180
  };
  images: string[];                // Array of ImageKit URLs
  remarks?: string[];              // Admin remarks/updates
  submittedBy: ObjectId;           // Reference to User (citizen)
  assignedTo?: ObjectId;           // Reference to User (admin)
  department?: string;             // Assigned department name
  resolution?: string;             // Resolution description
  resolutionDate?: Date;           // When resolved
  createdAt: Date;                 // Submission date
  updatedAt: Date;                 // Last update
}
```

**Categories**:
- Public Works
- Water & Sewage
- Transportation
- Parks & Recreation
- Building & Safety
- Environmental Services
- Public Health
- Street Lighting
- Waste Management
- Traffic Management

**Indexes**:
- `{ status: 1, priority: 1 }` - For filtering by status and priority
- `{ submittedBy: 1 }` - For citizen's complaints
- `{ assignedTo: 1 }` - For admin's assigned complaints
- `{ category: 1 }` - For category-based queries
- `{ createdAt: -1 }` - For sorting by date

### Department Model

```typescript
{
  _id: ObjectId;
  name: string;                    // Unique department name
  description: string;             // Department description
  head: ObjectId;                  // Reference to User (admin)
  members: ObjectId[];             // Array of User references (admins)
  categories: string[];            // Assigned complaint categories
  isActive: boolean;               // Department status (default: true)
  createdAt: Date;                 // Auto-generated
  updatedAt: Date;                 // Auto-generated
}
```

**Indexes**: None (name has unique constraint)

---

## 📦 Installation

### Prerequisites

- **Node.js**: Version 18 or higher
- **MongoDB**: Local installation or MongoDB Atlas account
- **ImageKit Account**: For image storage ([Sign up here](https://imagekit.io/))

### Step-by-Step Setup

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd project
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables**
   
   Create a `.env.local` file in the root directory:
   
   ```env
   # MongoDB Configuration
   MONGODB_URI=mongodb://localhost:27017/fixmycity
   # For production: mongodb+srv://username:password@cluster.mongodb.net/fixmycity

   # ImageKit Configuration
   IMAGEKIT_PUBLIC_KEY=your_imagekit_public_key
   IMAGEKIT_PRIVATE_KEY=your_imagekit_private_key
   IMAGEKIT_URL_ENDPOINT=https://ik.imagekit.io/your_imagekit_id

   # JWT Secrets (use strong random strings in production)
   JWT_SECRET=your_jwt_secret_key_here
   JWT_REFRESH_SECRET=your_jwt_refresh_secret_here

   # Next.js Configuration
   NEXTAUTH_URL=http://localhost:3000
   NEXTAUTH_SECRET=your_nextauth_secret_here
   ```

4. **Set up MongoDB**
   
   **Option A: Local MongoDB**
   ```bash
   # Install MongoDB locally
   # macOS: brew install mongodb-community
   # Ubuntu: sudo apt install mongodb
   # Windows: Download from mongodb.com
   
   # Start MongoDB service
   mongod
   ```
   
   **Option B: MongoDB Atlas (Cloud)**
   - Create account at [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)
   - Create a new cluster
   - Get connection string and update `MONGODB_URI` in `.env.local`

5. **Set up ImageKit**
   - Create account at [ImageKit](https://imagekit.io/)
   - Navigate to Developer Options
   - Copy your:
     - Public Key
     - Private Key
     - URL Endpoint
   - Update ImageKit configuration in `.env.local`

6. **Run the development server**
   ```bash
   npm run dev
   ```

7. **Open your browser**
   
   Navigate to [http://localhost:3000](http://localhost:3000)

8. **Create initial users** (Optional)
   
   You can create users through the registration flow or directly in MongoDB:
   
   ```javascript
   // Example: Create Super Admin in MongoDB
   db.users.insertOne({
     name: "Super Admin",
     email: "admin@fixmycity.com",
     password: "$2a$10$...", // Use bcryptjs to hash password
     role: "super-admin",
     isActive: true,
     createdAt: new Date(),
     updatedAt: new Date()
   })
   ```

---

## 🔌 API Endpoints

### Authentication

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | `/api/auth/login` | User login | No |
| POST | `/api/auth/register` | User registration | No |
| POST | `/api/auth/refresh` | Refresh access token | Refresh Token |
| POST | `/api/auth/logout` | User logout | Yes |

**Login Request Body**:
```json
{
  "email": "user@example.com",
  "password": "password123",
  "role": "citizen" // or "admin" or "super-admin"
}
```

**Login Response**:
```json
{
  "user": {
    "id": "...",
    "name": "John Doe",
    "email": "user@example.com",
    "role": "citizen"
  },
  "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

### Complaints

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/api/complaints` | Get all complaints (filtered by role) | Yes |
| POST | `/api/complaints` | Create new complaint | Yes (Citizen) |
| GET | `/api/complaints/[id]` | Get single complaint | Yes |
| PUT | `/api/complaints/[id]` | Update complaint | Yes (Admin/Super Admin) |
| DELETE | `/api/complaints/[id]` | Delete complaint | Yes (Super Admin) |

**Create Complaint Request**:
```json
{
  "title": "Pothole on Main Street",
  "description": "Large pothole causing traffic issues",
  "category": "Transportation",
  "priority": "high",
  "location": "123 Main St, City",
  "coordinates": {
    "latitude": 40.7128,
    "longitude": -74.0060
  },
  "images": ["https://ik.imagekit.io/..."]
}
```

**Query Parameters for GET /api/complaints**:
- `status`: Filter by status (submitted, in-progress, resolved, closed)
- `priority`: Filter by priority (low, medium, high, critical)
- `category`: Filter by category
- `department`: Filter by department (Admin only)

### Users

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/api/users` | Get all users | Yes (Super Admin) |
| POST | `/api/users` | Create new user | Yes (Super Admin) |
| GET | `/api/users/[id]` | Get single user | Yes (Super Admin) |
| PUT | `/api/users/[id]` | Update user | Yes (Super Admin) |
| DELETE | `/api/users/[id]` | Delete user | Yes (Super Admin) |

### Departments

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/api/departments` | Get all departments | Yes |
| POST | `/api/departments` | Create new department | Yes (Super Admin) |
| GET | `/api/departments/[id]` | Get single department | Yes |
| PUT | `/api/departments/[id]` | Update department | Yes (Super Admin) |
| DELETE | `/api/departments/[id]` | Delete department | Yes (Super Admin) |

### Upload

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | `/api/upload` | Upload images to ImageKit | Yes |

**Upload Request**: Multipart form data with image files

**Upload Response**:
```json
{
  "urls": [
    "https://ik.imagekit.io/your_id/image1.jpg",
    "https://ik.imagekit.io/your_id/image2.jpg"
  ]
}
```

### Dashboard

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/api/dashboard/stats` | Get dashboard statistics | Yes |

**Response** (varies by role):
```json
{
  "totalComplaints": 150,
  "newComplaints": 25,
  "inProgress": 50,
  "resolved": 75,
  "resolutionRate": 0.50,
  "avgResponseTime": "2.5h"
}
```

---

## 👥 User Roles

### Citizen

**Permissions**:
- ✅ Submit complaints
- ✅ View own complaints
- ✅ Track complaint status
- ✅ Upload images
- ❌ Cannot access admin features
- ❌ Cannot update complaint status
- ❌ Cannot view other users' complaints

**Dashboard Features**:
- Total complaints submitted
- Complaints by status (Pending, Active, Resolved)
- Success rate
- Quick actions (Submit New, View Map, Statistics)
- Recent updates

### Admin (Department Administrator)

**Permissions**:
- ✅ View assigned complaints
- ✅ Update complaint status
- ✅ Add resolution notes and remarks
- ✅ View citizen information
- ❌ Cannot create users or departments
- ❌ Cannot view complaints from other departments
- ❌ Cannot delete complaints

**Dashboard Features**:
- Department performance metrics
- Resolution rate and average response time
- Priority complaints list
- Assigned complaints by status
- Performance trends

### Super Admin

**Permissions**:
- ✅ Full system access
- ✅ Create users and departments
- ✅ View all complaints across all departments
- ✅ Manage system settings
- ✅ Assign/reassign complaints
- ✅ Delete complaints and users
- ✅ Generate system-wide reports

**Dashboard Features**:
- System-wide statistics
- All departments overview
- User management interface
- Department management
- Complaint routing and assignment
- Analytics and reporting

---

## 🚀 Deployment

### Build the Application

```bash
npm run build
```

This creates an optimized production build in the `.next` folder.

### Environment Variables for Production

Ensure all environment variables are set in your production environment:

```env
# Production MongoDB (use MongoDB Atlas)
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/fixmycity

# ImageKit (same keys work for production)
IMAGEKIT_PUBLIC_KEY=your_imagekit_public_key
IMAGEKIT_PRIVATE_KEY=your_imagekit_private_key
IMAGEKIT_URL_ENDPOINT=https://ik.imagekit.io/your_imagekit_id

# Strong JWT secrets (generate with: openssl rand -base64 32)
JWT_SECRET=<strong-random-secret>
JWT_REFRESH_SECRET=<strong-random-secret>

# Production URL
NEXTAUTH_URL=https://your-domain.com
NEXTAUTH_SECRET=<strong-random-secret>

# Node environment
NODE_ENV=production
```

### Deploy to Vercel (Recommended)

1. **Install Vercel CLI**
   ```bash
   npm install -g vercel
   ```

2. **Login to Vercel**
   ```bash
   vercel login
   ```

3. **Deploy**
   ```bash
   vercel
   ```

4. **Set Environment Variables**
   - Go to Vercel Dashboard → Project Settings → Environment Variables
   - Add all required environment variables
   - Redeploy to apply changes

5. **Custom Domain** (Optional)
   - Go to Project Settings → Domains
   - Add your custom domain

### Deploy to Other Platforms

**Netlify**:
```bash
npm run build
# Deploy the .next folder
```

**AWS / DigitalOcean / Other VPS**:
```bash
# Build the app
npm run build

# Start production server
npm start

# Or use PM2 for process management
pm2 start npm --name "fixmycity" -- start
```

**Docker**:
```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
RUN npm run build
EXPOSE 3000
CMD ["npm", "start"]
```

---

## 📝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Make your changes
4. Test thoroughly
5. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
6. Push to the branch (`git push origin feature/AmazingFeature`)
7. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License.

---

## 🤝 Support

For support and questions:
- **Email**: support@fixmycity.gov
- **Phone**: 1-800-FIX-CITY
- **Hours**: Monday-Friday 8AM-6PM, Saturday 9AM-2PM

---

## 🙏 Acknowledgments

- Built with [Next.js](https://nextjs.org/)
- UI components from [Radix UI](https://www.radix-ui.com/) and [shadcn/ui](https://ui.shadcn.com/)
- Icons from [Lucide](https://lucide.dev/)
- Image storage by [ImageKit](https://imagekit.io/)
- Database by [MongoDB](https://www.mongodb.com/)

---

**Made with ❤️ for better civic engagement**
