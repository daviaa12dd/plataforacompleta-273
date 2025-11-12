# ExecutiveAI Pro - Business Management SaaS Platform

## Overview
ExecutiveAI Pro is a full-stack SaaS platform designed for comprehensive business management, featuring AI capabilities, an Executive Dashboard, WhatsApp Business integration, a Notion-style workspace, and extensive business tools. The project aims to provide a robust solution for managing various aspects of a business, including CRM, project management, and financial oversight, with a focus on automation and intelligent insights.

## User Preferences
None documented yet.

## System Architecture
The platform utilizes a modern full-stack architecture with React 18 (TypeScript, Vite) for the frontend and Express.js (TypeScript) for the backend. PostgreSQL with Drizzle ORM serves as the primary database.

### UI/UX Decisions
- **Premium UI**: Features a dark theme with glassmorphism effects.
- **Component Libraries**: Leverages Tailwind CSS, Radix UI, and Shadcn/ui for a consistent and modern design system.
- **Notion-style Workspace**: Provides a rich editor, databases, and Kanban boards for flexible content and project management.

### Technical Implementations
- **Frontend**: React 18, TypeScript, Vite, React Query (TanStack) for data fetching, Wouter for routing, PWA support with offline capabilities.
- **Backend**: Express.js, TypeScript, PostgreSQL (Drizzle ORM), JWT authentication, session management, multi-tenant architecture, background job queues, rate limiting.
- **Unified Server**: A single Express instance serves both the API and the frontend, integrating Vite middleware for development and serving static files from `dist/` in production.
- **Database**: PostgreSQL managed by Replit, with Drizzle ORM for type-safe queries and automatic schema synchronization.
- **Forms Platform**: 100% customizable forms with Supabase persistence, supporting various elements, styles, scoring tiers, and completion pages. Form data includes `welcome_config` and `elements` as JSONB to preserve complete customization.
- **WhatsApp Auto-Labels System**: Automatically syncs Supabase form submissions, creates default color-coded labels, and uses background jobs to check for new forms.
- **Workspace Persistence**: Comprehensive persistence for workspace pages, boards, and databases in Supabase, ensuring all content, metadata, and relationships are correctly stored and retrieved.

### Feature Specifications
- **Executive Dashboard**: Real-time metrics and analytics.
- **Google Calendar Integration**: Automatic event synchronization.
- **Biometric Authentication**: Secure login.
- **Pluggy Banking**: Integration with over 200 Brazilian banks.
- **File Management**: Uploads with automatic OCR.
- **PWA**: Installable application with push notifications.
- **WhatsApp Business**: Messaging via Evolution API with automatic labels.
- **Multi-Tenant Support**: Isolated data and configurable credentials for multiple clients.
- **Background Jobs**: Implemented for email queues, analytics, push notifications, data processing, and form submission syncing.
- **Security Features**: Rate limiting, JWT token authentication, session-based auth with secure cookies, multi-tenant data isolation, and Bcrypt password hashing.

## External Dependencies
- **Supabase**: Used for database extensions, form data persistence, and real-time features.
- **Sentry**: Error tracking for both frontend and backend.
- **Better Stack**: Log monitoring.
- **PostgreSQL**: Primary database, managed by Replit.
- **Evolution API**: For WhatsApp Business integration.
- **Pluggy.ai**: For banking integrations.
- **Google Calendar API**: For calendar synchronization.
- **N8N**: For workflow automation, specifically for OCR in file management.
- **Redis (Optional)**: Can be configured for caching (currently using in-memory cache).
- **Resend (Optional)**: Can be configured for email services (currently disabled).