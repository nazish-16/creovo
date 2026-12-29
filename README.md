Creovo
From Ideas to Intelligent Interfaces.

Creovo is an AI-powered mobile application design platform that helps transform application ideas into structured mobile experiences.

It provides a project-based workspace for organizing screens, managing design systems, and defining navigation flows between different parts of an application.

Built with Next.js, React, MongoDB, and AI integrations, Creovo aims to simplify the journey from an initial product idea to a well-organized application design.

Overview

Designing an application involves more than creating individual screens. It requires organizing layouts, maintaining visual consistency, and defining how users navigate between screens.

Creovo brings these elements together in a unified design environment.

With project management, frame organization, navigation connections, and design-system configuration, it provides a foundation for building and managing mobile application designs.

Features
Project Management: Create and manage independent application design projects.
Frame Management: Organize individual application screens within projects.
Navigation Connections: Define relationships and navigation flows between screens.
Design System: Manage project themes and maintain consistent design configurations.
Interactive Workspace: Infrastructure for drag-and-drop, resizing, zooming, and panning.
AI Integration: AI infrastructure powered by OpenAI SDK, Vercel AI SDK, and OpenRouter.
Rendering & Export: Supporting infrastructure for browser rendering, PDF generation, and data visualization.
Tech Stack
Category	Technologies
Frontend	Next.js 16, React 19, TypeScript 5
Styling	Tailwind CSS 4, Radix UI
Database	MongoDB
ORM	Prisma 6
State Management	TanStack React Query, React Context
AI Integration	OpenAI SDK, Vercel AI SDK, OpenRouter
Authentication	Kinde Auth
Background Jobs	Inngest, Inngest Realtime
Interactions	dnd-kit, react-rnd
Workspace	react-zoom-pan-pinch
Visualization	Chart.js
Rendering & Export	Puppeteer, Chromium, jsPDF
Utilities	Zod, Axios, date-fns, Shiki
Architecture

Creovo follows a modular full-stack architecture built around Next.js.

The application separates its presentation, feature logic, authentication, AI integrations, background processing, and database operations.

mermaid
flowchart TD
    User --> App[Next.js Application]

    App --> UI[React UI]
    UI --> Features[Feature Modules]

    Features --> State[React Query / Context]
    Features --> API[Application Logic]

    API --> Auth[Kinde Auth]
    API --> AI[AI Integration]
    API --> DB[Prisma ORM]
    API --> Jobs[Inngest]

    AI --> OpenAI[OpenAI SDK]
    AI --> Router[OpenRouter]

    DB --> MongoDB[(MongoDB)]

    Jobs --> AI

Database Structure

Creovo currently uses three primary database models.

Model	Description
Project	Stores project information, theme settings, and design-system configuration.
Frame	Stores individual application screens and their HTML content.
Connection	Stores navigation relationships between frames.
Relationships
A project can contain multiple frames.
A project can contain multiple navigation connections.
Each frame belongs to a project.
Connections reference source and destination frames.

Default navigation connection:

ts
{
  label: "On Tap",
  type: "navigate"
}

Project Structure
text
creovo/
├── app/              # Next.js routes
├── components/       # Reusable UI components
├── constant/         # Application constants
├── context/          # React context providers
├── features/         # Feature modules
├── inngest/          # Background workflows
├── lib/              # Shared utilities and integrations
├── prisma/           # Database schema
├── public/           # Static assets
├── types/            # TypeScript definitions
│
├── next.config.ts
├── prisma.config.ts
├── proxy.ts
├── package.json
├── tsconfig.json
└── README.md

Getting Started
Prerequisites

Make sure you have the following installed:

Node.js
npm
MongoDB database
Kinde authentication credentials
Required AI provider credentials
Installation

1. Clone the repository

bash
git clone https://github.com/nazish-16/creovo.git

cd creovo


2. Install dependencies

bash
npm install


3. Configure environment variables

Create a .env file in the project root.

env
DATABASE_URL="your_mongodb_connection_string"


Add the remaining environment variables required by authentication, AI providers, and background workflows according to the application configuration.

4. Generate Prisma Client

bash
npx prisma generate


5. Start the development server

bash
npm run dev


Open http://localhost:3000 to access the application.

Available Scripts
Command	Description
npm run dev	Start development server
npm run build	Build the application
npm run start	Start production server
npm run lint	Run ESLint
npx prisma generate	Generate Prisma Client
Roadmap

Creovo is an evolving project with several planned improvements.

Natural language to mobile application design
AI-powered wireframe generation
Automated screen and component generation
Interactive user-flow visualization
Reusable design-system libraries
Collaborative design workspaces
Design versioning and history
Developer-friendly design exports
Frontend code generation
Advanced interactive prototyping

These features represent potential future improvements and are not necessarily available in the current implementation.

Project Status

Creovo is a personal development project that was paused due to limited AI API credits.

The repository remains available as a demonstration of its architecture, implementation, and technical direction.

Contributing

Contributions and suggestions are welcome.

Fork the repository.
Create a feature branch.
Implement your changes.
Test your implementation.
Submit a pull request.
bash
git checkout -b feature/your-feature

git add .
git commit -m "Add your feature"

git push origin feature/your-feature

Acknowledgements

Creovo is built using several open-source technologies and developer tools, including:

Next.js · React · MongoDB · Prisma · OpenAI · Vercel AI SDK · OpenRouter · Inngest · Kinde · Radix UI · Tailwind CSS

License

Refer to the repository for licensing information.

<p align="center">
<strong>Creovo</strong>
<br />
From Ideas to Intelligent Interfaces.
</p>
