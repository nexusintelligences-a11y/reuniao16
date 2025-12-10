# MeetFlow - Online Meeting Management Platform

## Overview

MeetFlow is a multi-tenant SaaS platform for scheduling and conducting online meetings, designed for businesses. It offers a comprehensive solution with video conferencing, calendar-based scheduling, meeting management, and automation workflows. Key capabilities include room creation, participant token generation, recording, transcription, and customizable public booking pages with white-label video room branding.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend
- **Framework**: React 19 with TypeScript
- **Styling**: TailwindCSS v4 with shadcn/ui (New York style)
- **State Management**: Zustand (local), TanStack Query (server)
- **Routing**: Wouter
- **Forms**: React Hook Form with Zod validation
- **Structure**: Page-based with protected routes, organized components (UI primitives, features, pages).

### Backend
- **Runtime**: Node.js with Express.js
- **Language**: TypeScript
- **API Style**: RESTful JSON API
- **Authentication**: JWT tokens
- **Build**: Vite for frontend, esbuild for backend. Serves static assets in production.

### Data Layer
- **Database**: PostgreSQL via Drizzle ORM
- **Schema**: Defined in `shared/schema.ts`, managed with Drizzle Kit.
- **Key Entities**: `users`, `tenants`, `usuariosTenant`, `reunioes`, `transcricoes`, `meeting_types`, `meeting_bookings`, `meeting_confirmation_pages`, `roomDesignConfig`.

### Multi-tenancy
Isolated data per tenant with individual 100ms credentials. Tenant context is enforced via middleware.

### Authentication Flow
Standard JWT-based authentication with client-side token storage and middleware validation.

### Feature Specifications
- **Public Booking Pages**: Customizable booking pages (`/agendar/{company}/{slug}`) with configurable meeting types, availability, and booking fields.
- **Public Video Meeting Room**: Client-facing video room (`/reuniao/{company}/{roomId}`) with company branding, lobby, and integrated 100ms functionality.
- **White-Label Video Room Customization**: Full customization of video meeting UI (colors, branding, lobby, in-meeting elements, end screen) stored in `roomDesignConfig` in the `tenants` table.
- **Bookings Management**: Dashboard for viewing and managing client bookings with filters and status updates.
- **Confirmation Pages Editor**: Tool to create and customize post-booking confirmation pages.

## External Dependencies

- **Video Conferencing**: 100ms (real-time video/audio, room creation, participant token generation)
  - Environment Variables: `HMS_APP_ACCESS_KEY`, `HMS_APP_SECRET`, `HMS_TEMPLATE_ID`, `HMS_MANAGEMENT_TOKEN`
- **Database**: PostgreSQL (via `DATABASE_URL`)
- **Automation**: n8n (webhook-based automation for meeting and booking events)
  - Environment Variable: `N8N_WEBHOOK_URL`

## Recent Changes

### December 10, 2025 - 100ms Video & Recording Fixes
**Bug Fixes: Video Display and Browser Recording**

Fixed critical issues with 100ms video conferencing integration:
- **Video Display Fix**: Rewrote `PeerVideo` component with proper async track attachment/detachment, cleanup on unmount, and detailed logging for debugging. Local webcam should now display correctly instead of showing avatar.
- **Recording Fix**: Updated browser recording to construct proper public meeting URL using `REPLIT_DEV_DOMAIN` with `?autoJoin=true&recording=true` parameters.
- **Auto-Join Support**: Public meeting room now supports auto-join via URL parameters, enabling 100ms beam to join automatically for recording.

**Modified Files:**
- `client/src/components/Meeting100ms.tsx`: PeerVideo component rewrite
- `client/src/pages/PublicMeetingRoom.tsx`: Added auto-join and recording bot support
- `server/routes.ts`: Fixed meeting URL construction for recording
- `server/services/hms100ms.ts`: Made meetingUrl required parameter

### December 10, 2025 - Google Meet-like Instant Meeting Creation
**New Feature: One-Click Meeting Creation with Shareable Link Modal**

Implemented a Google Meet-style meeting creation experience:
- Clicking "Reunião Instantânea" creates a meeting instantly with one click (no form required)
- A modal appears immediately showing:
  - Success confirmation with checkmark icon
  - The meeting code/link with copy button
  - "Adicionar pessoas" option to invite via email
  - "Copiar link da reunião" to share the link
  - "Participar agora" button to join immediately
- Email invites open the user's default email client with pre-filled subject and meeting link
- Link copying provides toast notification feedback

**New Component:**
- `InstantMeetingModal.tsx`: Modal component that displays after meeting creation

### Development Setup
```bash
npm install --legacy-peer-deps  # Required due to React 19 peer dep conflicts
npm run db:push                 # Push schema to database  
npm run dev                     # Start development server on port 5000
```

### Deployment
The app is configured for autoscale deployment:
- Build: `npm run build`
- Run: `npm start`