# Overview

This is a full-stack web application built with React on the frontend and Express.js on the backend. The application is an EthOS-themed meme generator that displays random crypto Twitter (CT) phrases with authentic EthOS branding. It features a responsive design optimized for both mobile and desktop, uses modern web development practices with TypeScript, Tailwind CSS for styling, and shadcn/ui components for the user interface. The backend is set up to handle RESTful API routes and includes database integration capabilities through Drizzle ORM.

## Recent Changes (August 2025)
- Rebranded from "SIGN" to "EthOS" throughout the application
- Updated logo and text colors to use blue themes (#87CEEB, blue-500)
- Replaced background with custom EthOS image with blue pastel aesthetic
- Implemented comprehensive responsive design for mobile and desktop compatibility
- Updated phrase collection to 177 authentic crypto Twitter expressions with EthOS terminology
- Applied glass effect styling consistently across all UI components
- Optimized background rendering for different screen sizes
- Fixed deployment issues for Vercel with proper static build configuration
- Added vercel.json and deployment documentation for static hosting

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture
- **Framework**: React 18 with TypeScript using Vite as the build tool
- **Routing**: Wouter for client-side routing with a simple route structure (Home page and 404 fallback)
- **Styling**: Tailwind CSS with shadcn/ui component library for consistent design system
- **State Management**: TanStack Query (React Query) for server state management
- **UI Components**: Comprehensive set of shadcn/ui components including forms, dialogs, tables, charts, and navigation elements
- **Theme System**: Dark/light mode support with CSS custom properties

## Backend Architecture
- **Framework**: Express.js with TypeScript
- **Build System**: ESBuild for production builds, tsx for development
- **Development Setup**: Vite integration for seamless full-stack development experience
- **API Structure**: RESTful API with `/api` prefix, currently skeleton implementation
- **Error Handling**: Centralized error handling middleware
- **Logging**: Request/response logging with duration tracking for API endpoints

## Data Storage
- **ORM**: Drizzle ORM configured for PostgreSQL
- **Database**: PostgreSQL (configured but may not be provisioned yet)
- **Schema Management**: Database migrations handled through Drizzle Kit
- **Current Storage**: In-memory storage implementation as fallback (MemStorage class)
- **Data Models**: User entity with username/password fields and UUID primary keys

## Authentication & Authorization
- **Session Management**: Connect-pg-simple for PostgreSQL session storage
- **User Model**: Basic user schema with username and password fields
- **Storage Interface**: Abstracted storage interface supporting user CRUD operations

# External Dependencies

## Core Framework Dependencies
- **@neondatabase/serverless**: PostgreSQL serverless database driver
- **drizzle-orm & drizzle-kit**: Modern TypeScript ORM and migration toolkit
- **express**: Web application framework for Node.js
- **react & react-dom**: Frontend UI library and DOM renderer
- **vite**: Frontend build tool and development server

## UI and Styling
- **@radix-ui/***: Complete set of accessible UI primitives (40+ components)
- **tailwindcss**: Utility-first CSS framework
- **shadcn/ui**: Pre-built component library built on Radix UI
- **lucide-react**: Icon library for React applications

## Development and Build Tools
- **typescript**: Static type checking
- **esbuild**: Fast JavaScript bundler for production builds
- **tsx**: TypeScript execution engine for development
- **@replit/vite-plugin-***: Replit-specific development tools and error handling

## Data Management
- **@tanstack/react-query**: Server state management and caching
- **wouter**: Lightweight client-side routing
- **zod**: TypeScript-first schema validation
- **date-fns**: Modern date utility library

## Form and Validation
- **react-hook-form**: Performant forms with easy validation
- **@hookform/resolvers**: Validation resolvers for various schema libraries