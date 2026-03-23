# Hostel Management System

A comprehensive, fully-commented hostel management platform built with modern web technologies. Manage student accommodations, room allocations, payments, and more with ease.

## 🎯 Features

### Authentication System
- **Secure Login/Signup** - JWT-based authentication with bcrypt password hashing
- **Role-Based Access Control** - Three user roles: Admin, Warden, and Student
- **Session Management** - Token-based authentication for API requests

### Admin Dashboard
- **User Management** - View, filter, and manage all users with pagination
- **Block Management** - Create and manage hostel blocks with occupancy tracking
- **Statistics Dashboard** - Real-time statistics of users, blocks, and rooms
- **Room Management** - Track room allocations and availability

### Student Portal
- **Personal Information** - View profile and hostel assignment
- **Room Details** - See assigned room and block information
- **Maintenance Requests** - Submit and track maintenance requests
- **Payment Status** - View hostel fees and payment history

### Warden Features
- **Block Management** - Manage assigned blocks and rooms
- **Student Management** - View students in assigned blocks
- **Maintenance Tracking** - Handle maintenance requests
- **Visitor Management** - Track visitor logs

## 🏗️ Architecture

### Frontend
- **Framework**: Next.js 16 with React 19
- **Styling**: Tailwind CSS v4 with responsive design
- **State Management**: React hooks with custom `useAuth` hook
- **Components**: shadcn/ui component library
- **HTTP Client**: Native Fetch API with comprehensive error handling

### Backend
- **Runtime**: Node.js with Next.js API Routes
- **Database**: PostgreSQL (Neon serverless)
- **Authentication**: JWT tokens + bcryptjs password hashing
- **Middleware**: Custom authentication and authorization middleware
- **API Patterns**: RESTful API with role-based access control

### Database
7 main tables with relationships:
- **users** - User accounts with roles and personal info
- **blocks** - Hostel blocks with capacity and location
- **rooms** - Individual rooms with availability status
- **students** - Student details and room allocations
- **payments** - Payment records and history
- **maintenance** - Maintenance requests and tracking
- **visitor_logs** - Visitor entry/exit records

## 📋 File Structure & Comments

Every file includes comprehensive inline comments explaining:
- **Function purpose** - What each function does
- **Parameters** - Input types and descriptions
- **Return values** - What the function returns
- **Usage examples** - How to use the function
- **Error handling** - How errors are handled
- **API endpoints** - Request/response formats

### Key Files with Full Documentation:

```
/lib/
  ├── auth.ts          - Password hashing and JWT token management
  ├── db.ts            - Database connection utilities
  └── middleware.ts    - Authentication and authorization middleware

/app/api/
  ├── auth/
  │   ├── login/route.ts     - User login endpoint
  │   └── signup/route.ts    - User registration endpoint
  ├── users/route.ts         - User listing with pagination
  └── blocks/route.ts        - Block CRUD operations

/app/
  ├── page.tsx                     - Landing page with feature overview
  ├── auth/
  │   ├── login/page.tsx          - Login form with validation
  │   └── signup/page.tsx         - Signup form with role selection
  └── dashboard/
      ├── page.tsx                 - Admin dashboard with statistics
      ├── users/page.tsx           - User management interface
      └── blocks/page.tsx          - Block management with form

/hooks/
  └── use-auth.ts       - Authentication state management hook

/scripts/
  └── create-schema.sql - Complete database schema setup
```

## 🚀 Getting Started

### Prerequisites
- Node.js 18+
- PostgreSQL database (Neon)
- npm or pnpm package manager

### Installation

1. **Install dependencies:**
   ```bash
   npm install
   # or
   pnpm install
   ```

2. **Set up environment variables:**
   Create a `.env.local` file:
   ```
   DATABASE_URL=your_neon_connection_string
   JWT_SECRET=your_secret_key_here
   ```

3. **Run database migrations:**
   The migration script creates all necessary tables:
   ```bash
   # Run via the UI or directly
   npm run db:migrate
   ```

4. **Start development server:**
   ```bash
   npm run dev
   ```

   Visit `http://localhost:3000`

## 📖 How the Code Is Organized

### Authentication Flow
```
User Input → Form Validation → API Call → Database Query → JWT Generation → Storage
```

### API Request Flow
```
Client Request → Middleware (Auth Check) → Role Validation → Business Logic → Database → Response
```

### Responsive Design
All components use **mobile-first** approach with Tailwind breakpoints:
- `sm:` - Small screens (640px+)
- `md:` - Medium screens (768px+)
- `lg:` - Large screens (1024px+)

## 🔐 Security Features

- **Password Hashing** - bcryptjs with 10 salt rounds
- **JWT Tokens** - 24-hour expiration for security
- **Role-Based Access** - Middleware validates user roles
- **SQL Injection Protection** - Parameterized queries via Neon
- **HTTP-Only Tokens** - Stored securely in localStorage
- **Input Validation** - Server-side validation on all inputs

## 📱 Responsive Design

All pages are fully responsive:
- **Mobile** - Optimized for small screens with stacked layouts
- **Tablet** - Adjusted spacing and multi-column layouts
- **Desktop** - Full-featured with side-by-side panels

Components use:
- Flexbox for layouts (primary method)
- CSS Grid for complex 2D layouts
- Responsive Tailwind utilities (md:, lg:, etc.)
- Mobile-first CSS approach

## 🎓 Code Comments Structure

Each file follows this pattern:

```typescript
/**
 * Module/Component Description
 * 
 * What this module does and key features
 * 
 * Features:
 * - Feature one
 * - Feature two
 */

/**
 * Function Description
 * 
 * @param paramName - Description of parameter
 * @returns Description of return value
 * @example
 * const result = functionName(param)
 */
function functionName(param: Type) {
  // Inline comments for complex logic
  const result = ...
  return result
}
```

## 🧪 Testing the Application

### Test User Accounts

**Admin Account** (for testing admin features):
- Email: admin@example.com
- Password: admin123
- Role: Admin

**Student Account** (for testing student features):
- Email: student@example.com
- Password: student123
- Role: Student
- Student ID: STU001

**Warden Account** (for testing warden features):
- Email: warden@example.com
- Password: warden123
- Role: Warden

### Testing Flows

1. **Signup Flow**:
   - Visit `/auth/signup`
   - Fill form with unique email
   - Select role
   - Get auto-logged in

2. **Login Flow**:
   - Visit `/auth/login`
   - Enter credentials
   - Redirected to appropriate dashboard

3. **Dashboard Features**:
   - Admin: Create blocks, view users
   - Warden: Manage assigned blocks
   - Student: View assignments, request maintenance

## 🛠️ API Endpoints Reference

### Authentication
- `POST /api/auth/login` - User login
- `POST /api/auth/signup` - User registration

### Users
- `GET /api/users` - List all users (Admin only)
  - Query: `page`, `limit`, `role`

### Blocks
- `GET /api/blocks` - List all blocks
- `POST /api/blocks` - Create block (Admin only)

## 📚 Understanding the Codebase

### Key Concepts Explained

**JWT Authentication**:
- User logs in → Password verified → JWT token generated → Token stored → Included in API requests → Verified on backend

**Role-Based Access**:
- Each endpoint checks user role before allowing access
- Middleware extracts and verifies tokens automatically
- Three roles: admin, warden, student with different permissions

**Responsive Components**:
- Mobile-first CSS using Tailwind's responsive prefixes
- Conditional rendering for desktop/mobile views
- Touch-friendly button sizes on mobile

**Form Validation**:
- Client-side validation for user experience
- Server-side validation for security
- Error messages displayed to user

## 🔄 Data Flow Example

### Creating a Block (Admin Feature):

```
1. Admin fills form on /dashboard/blocks
2. Form validated on client
3. POST /api/blocks with block data
4. API middleware verifies JWT token
5. Middleware checks user is admin
6. SQL INSERT creates block in database
7. API returns created block
8. Frontend updates blocks list
9. Success message displayed to user
```

## 🚨 Error Handling

- **Authentication Errors** - Redirect to login
- **Authorization Errors** - Return 403 Forbidden
- **Validation Errors** - Display user-friendly messages
- **Database Errors** - Generic error message to prevent info leakage
- **Network Errors** - Retry logic and error notifications

## 📈 Future Enhancements

- Email notifications for important events
- Advanced analytics and reporting
- SMS notifications for students
- Integration with payment gateways
- Real-time updates with WebSockets
- Multi-language support
- Dark mode theme

## 📝 License

This project is open source and available under the MIT License.

## 💡 Tips for Understanding the Code

1. **Start with `/app/page.tsx`** - See the home page structure
2. **Check `/app/auth/login/page.tsx`** - Understand authentication flow
3. **Review `/lib/auth.ts`** - See security utilities
4. **Explore `/app/api/`** - Learn API patterns
5. **Look at comments** - Every function explains itself
6. **Follow types** - TypeScript helps understand data flow

Every file is well-documented with comments explaining the "why" behind the code, making it easy to learn and modify!
