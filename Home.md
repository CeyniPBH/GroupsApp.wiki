# GroupsApp Frontend.
is a React + TypeScript frontend for a distributed instant messaging application, similar to WhatsApp or Telegram.
The frontend is designed to interact with multiple backend services through APIs and web sockets, supporting authentication, group chat, contact management, and real-time messaging.

## Architecture.
The system is composed of:
 - Frontend (React).
 - API Gateway.
 - Auth Service.
 - User Service.
 - Group Service.
 - Message Service.
 - File Service.

Comunication patterns:
 - REST API.
 - gRPC.
 - RabbitMQ.

Infrastructure technologies:
 - Docker.
 - Kubernetes.
 - AWS.

## Key Frontend Responsibilities.
- Authentication and user registration.
- Displaying group/contact lists.
- Rendering chat messages and message threads.
- Sending/receiving messages in real time using Socket.IO.
- Opening popups for group creation and request handling.
- Integrating with backend APIs for user, group, and message services.

## Major Dependencies.
- `react`, `react-dom`
- `react-router`, `react-router-dom`
- axios
- socket.io-client
- framer-motion
- `@heroicons/react`
- `vite`
- `typescript`
- `eslint`
- `tailwindcss`

## Local Setup.
### Common scripts.
- `npm run dev` — start Vite development server.
- `npm run build` — build production assets.
- `npm run preview` — preview production build.
- `npm run lint` — run ESLint.

### Notes.
- The project is a Vite + React + TypeScript application.
- It uses Tailwind CSS via Vite plugin.
- The frontend likely depends on a backend services environment to work fully.

## [Backend README](https://github.com/CeyniPBH/GroupsApp-backend/blob/main/README.md/)