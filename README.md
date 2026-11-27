Creovo

An AI-powered mobile application design engine that transforms ideas into structured, scalable mobile experiences.

Creovo is a mobile app design platform built to simplify the process of turning product ideas into organized application designs. It combines AI integrations, interactive design workspaces, design-system management, and screen navigation architecture to provide a structured approach to mobile application design.

The goal of Creovo is to bridge the gap between an initial application concept and a well-organized mobile experience.

Overview

Designing a mobile application involves more than creating individual screens. It requires planning user journeys, organizing layouts, maintaining visual consistency, and defining how different screens interact.

Creovo approaches this problem through a project-based design environment where application designs are organized into projects, frames, and connections.

The application is built using Next.js and React, with MongoDB for persistence, Prisma as the ORM, and AI provider integrations for intelligent application workflows.

Key Features
AI Integration

Creovo integrates AI development infrastructure using the OpenAI SDK, Vercel AI SDK, and OpenRouter provider.

These integrations provide the foundation for AI-powered design and application-generation workflows.

Project Management

Projects act as the primary workspace for organizing mobile application designs.

Each project maintains its own configuration, theme, design-system settings, frames, and navigation connections.

Frame Management

Frames represent individual screens within a project.

Each frame stores its title and HTML content and belongs to a parent project.

Navigation Connections

Creovo includes a connection model that establishes relationships between different frames.

Connections maintain source and destination frame identifiers, interaction labels, and navigation types.

Design System Management

Projects include theme configuration and a design-system locking mechanism to support consistent design decisions across screens.

Interactive Workspace

The application includes libraries for drag-and-drop interactions, resizing, zooming, and panning.

This provides the foundation for an interactive visual design environment.

Rendering and Export Infrastructure

The project includes browser automation, PDF generation, chart visualization, and syntax-highlighting dependencies to support rendering and output-related functionality.

System Architecture

Creovo follows a modular full-stack architecture built on the Next.js framework.

The application is organized into separate layers for user interface rendering, feature logic, authentication, AI integrations, background processing, and database operations.

High-Level Architecture
mermaid
flowchart TD
    User[User] --> App[Next.js Application]

    App --> UI[React Components]
    UI --> Features[Feature Modules]

    Features --> State[React Query / Context]
    Features --> API[Application Logic]

    API --> Auth[Kinde Authentication]
    API --> AI[AI Integration Layer]
    API --> DB[Prisma ORM]
    API --> Jobs[Inngest]

    AI --> OpenAI[OpenAI SDK]
    AI --> OpenRouter[OpenRouter Provider]

    DB --> MongoDB[(MongoDB)]

    Jobs --> AI

Architecture Components

Presentation Layer

Responsible for rendering the application interface and handling user interactions.

Technologies:

Next.js
React
TypeScript
Tailwind CSS
Radix UI
Lucide React

Component Layer

Contains reusable interface components and interactive building blocks.

Technologies:

Radix UI
dnd-kit
react-rnd
react-zoom-pan-pinch

Feature Layer

Organizes application functionality into independent modules under the features/ directory.

This separation helps maintain application logic and makes individual features easier to extend.

Application Layer

Handles application-level operations and communication between the feature modules, authentication, AI integrations, and database.

AI Integration Layer

Provides the infrastructure for connecting AI models and providers.

Technologies:

OpenAI SDK
Vercel AI SDK
OpenRouter AI SDK Provider

Background Processing Layer

Uses Inngest for event-driven and background workflow infrastructure, with Inngest Realtime available for realtime capabilities.

Data Layer

Uses Prisma Client to interact with MongoDB through a structured data model.

Database Architecture

Creovo uses MongoDB as its database and Prisma ORM for database access.

The current database schema contains three primary models: Project, Frame, and Connection.

Entity Relationship Diagram
mermaid
erDiagram
    PROJECT ||--o{ FRAME : contains
    PROJECT ||--o{ CONNECTION : contains

    PROJECT {
        ObjectId id PK
        String userId
        String name
        String theme
        Boolean designSystemLocked
        String thumbnail
        DateTime createdAt
        DateTime updatedAt
    }

    FRAME {
        ObjectId id PK
        String title
        String htmlContent
        ObjectId projectId FK
        DateTime createdAt
        DateTime updatedAt
    }

    CONNECTION {
        ObjectId id PK
        String projectId FK
        ObjectId fromId
        ObjectId toId
        String label
        String type
    }

Project Model

The Project model represents an individual application design workspace.

Field	Description
id	Unique project identifier
userId	Project owner's user identifier
name	Project name
theme	Project theme configuration
designSystemLocked	Design-system lock state
thumbnail	Project thumbnail
createdAt	Creation timestamp
updatedAt	Last modification timestamp

A project can contain multiple frames and connections.

Frame Model

The Frame model represents an individual screen within a project.

Field	Description
id	Unique frame identifier
title	Screen title
htmlContent	HTML representation of the frame
projectId	Parent project identifier
createdAt	Creation timestamp
updatedAt	Last modification timestamp

Each frame belongs to a project. Deleting its parent project also deletes its associated frames through the configured cascade relationship.

Connection Model

The Connection model represents relationships between screens.

Field	Description
id	Unique connection identifier
projectId	Associated project
fromId	Source frame identifier
toId	Destination frame identifier
label	Interaction label
type	Connection type

The default connection label is On Tap, and the default connection type is navigate.

Technology Stack
Frontend
Technology	Purpose
Next.js 16	Full-stack React framework
React 19	UI development
TypeScript 5	Static typing
Tailwind CSS 4	Styling
Radix UI	Accessible UI primitives
Lucide React	Icons
Sonner	Toast notifications
next-themes	Theme management
State Management and Data Handling
Technology	Purpose
TanStack React Query	Server-state management
React Context	Shared application state
Axios	HTTP requests
Zod	Schema validation
date-fns	Date manipulation
AI and Model Integration
Technology	Purpose
OpenAI SDK	AI model integration
Vercel AI SDK	AI application infrastructure
OpenRouter Provider	Access to OpenRouter models
Backend and Authentication
Technology	Purpose
Next.js	Application server and routing
Kinde Auth	Authentication
Inngest	Background workflows
Inngest Realtime	Realtime workflow infrastructure
Database
Technology	Purpose
MongoDB	NoSQL database
Prisma 6	ORM
Prisma Client	Database queries
Interactive Design and Rendering
Technology	Purpose
dnd-kit	Drag-and-drop interactions
react-rnd	Resizable and draggable components
react-zoom-pan-pinch	Zoom and pan functionality
Chart.js	Data visualization
React Chart.js 2	React chart integration
Puppeteer	Browser automation
Chromium	Browser runtime
jsPDF	PDF generation
Shiki	Syntax highlighting
Development Tools
Technology	Purpose
ESLint 9	Code linting
npm	Package management
PostCSS	CSS processing
Prisma CLI	Database tooling
Project Structure
text
creovo/
│
├── app/                    # Next.js application routes
│
├── components/             # Reusable UI components
│
├── constant/               # Application constants
│
├── context/                # React context providers
│
├── features/               # Feature-based modules
│
├── inngest/                # Background workflow logic
│
├── lib/                    # Shared utilities and integrations
│
├── prisma/
│   └── schema.prisma       # MongoDB data models
│
├── public/
│   └── assets/             # Static assets
│
├── types/                  # TypeScript definitions
│
├── next.config.ts          # Next.js configuration
├── prisma.config.ts        # Prisma configuration
├── proxy.ts                # Application proxy configuration
├── package.json            # Dependencies and scripts
├── tsconfig.json           # TypeScript configuration
└── README.md

Getting Started
Prerequisites

Make sure you have the following installed:

Node.js
npm
MongoDB database
Required authentication and AI provider credentials
Installation

Clone the repository:

bash
git clone https://github.com/nazish-16/creovo.git

cd creovo


Install dependencies:

bash
npm install

Environment Configuration

Create a .env file in the root directory.

The database connection is configured through:

env
DATABASE_URL="your_mongodb_connection_string"


Add any additional environment variables required by the authentication, AI, and background processing integrations. Refer to their usage in the source code for the exact variable names.

Generate Prisma Client
bash
npx prisma generate

Run Development Server
bash
npm run dev


Open:

text
http://localhost:3000

Available Scripts
Command	Description
npm run dev	Start development server
npm run build	Build production application
npm run start	Start production server
npm run lint	Run ESLint
npx prisma generate	Generate Prisma Client

Prisma Client generation is also configured as an npm post-install script.

Design and Engineering Principles

Creovo is organized around several engineering principles.

Modularity

Features are separated into dedicated modules to keep application functionality organized and maintainable.

Reusability

Shared components and utilities reduce duplication and help maintain consistent application behavior.

Type Safety

TypeScript and Zod provide a foundation for strongly typed application logic and data validation.

Structured Data

The project, frame, and connection models provide a clear structure for organizing application designs and screen relationships.

Extensibility

The AI integrations and background processing infrastructure provide a foundation for introducing additional intelligent workflows.

Future Scope

Potential areas for further development include:

Natural-language-to-mobile-design generation.
AI-powered wireframe creation.
Automated screen and component generation.
Interactive user-flow visualization.
Reusable design-system libraries.
Collaborative design workspaces.
Design versioning and history.
Exporting designs into developer-friendly formats.
Generating frontend code from approved designs.
Advanced prototyping and screen interactions.

These are potential extensions to the platform rather than claims about currently implemented functionality.

Current Project Status

Creovo is a personal development project that was paused during development due to limited AI API credits.

The repository remains available as a demonstration of the application's architecture, implementation, and technical direction.

Contributing

Contributions, suggestions, and improvements are welcome.

Fork the repository.
Create a feature branch.
Make your changes.
Test the implementation.
Submit a pull request.
bash
git checkout -b feature/your-feature

git add .

git commit -m "Add your feature"

git push origin feature/your-feature

Creovo
An exploration of AI-powered mobile application design and intelligent design systems.
