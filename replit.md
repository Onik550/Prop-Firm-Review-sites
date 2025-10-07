# Overview

This is a modern full-stack web application built to showcase FundedNext, a prop trading firm. The project presents a comprehensive review of FundedNext's trading challenges, payout structure, and legitimacy for aspiring prop traders. The application features a professional landing page with detailed company information, challenge comparisons, user reviews, FAQs, and call-to-action sections.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture
The frontend is built using React with TypeScript and follows a component-based architecture. The application uses Vite as the build tool and development server, providing fast hot module replacement and optimized production builds. The UI is implemented with shadcn/ui components built on Radix UI primitives, ensuring accessibility and consistent design patterns.

**Key Design Decisions:**
- **React with TypeScript**: Chosen for type safety and better developer experience
- **Vite**: Selected over Create React App for faster development builds and better ES module support
- **Wouter**: Lightweight client-side routing solution instead of React Router to minimize bundle size
- **TanStack Query**: Used for server state management and caching
- **Component Structure**: Organized into reusable UI components and page-specific components for maintainability

## Styling and Design System
The application uses Tailwind CSS for styling with a custom design system based on shadcn/ui. The design follows a modern, professional aesthetic suitable for a financial services review site.

**Styling Approach:**
- **Tailwind CSS**: Utility-first CSS framework for rapid development
- **CSS Custom Properties**: Used for theming and design tokens
- **Responsive Design**: Mobile-first approach with responsive breakpoints
- **Design Tokens**: Centralized color palette and spacing system

## Backend Architecture
The backend follows a minimal Express.js architecture with a focus on serving the React application and providing a foundation for future API endpoints. The server includes middleware for request logging, error handling, and development tooling.

**Server Structure:**
- **Express.js**: Lightweight web framework for Node.js
- **Modular Route Registration**: Organized route handling system
- **Development Integration**: Seamless Vite integration for development
- **Error Handling**: Centralized error handling middleware

## Data Layer
The application is configured with Drizzle ORM for database operations, though the current implementation uses in-memory storage for user data. The schema defines a basic user model with username and password fields.

**Database Design:**
- **Drizzle ORM**: Type-safe database toolkit chosen for its TypeScript integration
- **PostgreSQL**: Configured as the target database with connection via DATABASE_URL
- **Schema Definition**: Centralized in shared directory for type safety across frontend and backend
- **Migration System**: Drizzle Kit for database schema management

## Development and Build System
The project uses modern development tooling with TypeScript for type safety across the entire stack. The monorepo structure allows sharing of types between frontend and backend.

**Build Configuration:**
- **TypeScript**: Configured with strict type checking and path mapping
- **ESBuild**: Used for production backend bundling
- **Shared Types**: Common schema definitions shared between client and server
- **Development Server**: Vite dev server with Express API integration

# External Dependencies

## UI and Styling
- **@radix-ui/***: Comprehensive set of accessible UI primitives
- **tailwindcss**: Utility-first CSS framework
- **class-variance-authority**: Utility for creating component variants
- **lucide-react**: Icon library

## State Management and Data Fetching
- **@tanstack/react-query**: Server state management and caching
- **react-hook-form**: Form state management with validation
- **@hookform/resolvers**: Form validation resolvers

## Database and Validation
- **drizzle-orm**: Type-safe SQL toolkit
- **@neondatabase/serverless**: Serverless PostgreSQL driver
- **drizzle-zod**: Zod integration for schema validation
- **zod**: Runtime type validation

## Development and Build Tools
- **vite**: Fast build tool and development server
- **esbuild**: JavaScript bundler for production builds
- **tsx**: TypeScript execution for Node.js
- **@replit/vite-plugin-runtime-error-modal**: Development error overlay

## Additional Libraries
- **wouter**: Lightweight client-side routing
- **date-fns**: Date utility library
- **nanoid**: URL-safe unique ID generator
- **cmdk**: Command palette component