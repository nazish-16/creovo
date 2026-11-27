
# Creovo

### An AI-Powered Mobile Application Design Engine

**Creovo** is an AI-powered mobile application design platform that transforms ideas into structured, scalable mobile experiences.

It simplifies the process of turning product concepts into organized application designs by combining AI integrations, interactive design workspaces, design-system management, and screen navigation architecture.

The goal of Creovo is to bridge the gap between an initial application concept and a well-organized mobile experience.

---

## Overview

Designing a mobile application involves more than creating individual screens. It requires planning user journeys, organizing layouts, maintaining visual consistency, and defining how different screens interact.

Creovo approaches this problem through a project-based design environment where application designs are organized into projects, frames, and connections.

The application is built using **Next.js and React**, with **MongoDB** for persistence, **Prisma** as the ORM, and AI provider integrations for intelligent application workflows.

## Key Features

### AI Integration

Creovo integrates AI development infrastructure using the OpenAI SDK, Vercel AI SDK, and OpenRouter provider.

These integrations provide the foundation for AI-powered design and application-generation workflows.

- OpenAI SDK integration
- Vercel AI SDK for AI-powered workflows
- OpenRouter provider for accessing different AI models
- Extensible architecture for future AI-powered design capabilities

### Project Management

Projects act as the primary workspace for organizing mobile application designs.

Each project maintains its own:

- Project configuration
- Theme settings
- Design-system settings
- Frames
- Navigation connections

### Frame Management

Frames represent individual screens within a project.

Each frame stores:

- Screen title
- HTML content
- Parent project reference
- Creation timestamp
- Modification timestamp

### Navigation Connections

Creovo includes a connection model that establishes relationships between different frames.

Connections maintain:

- Source frame identifier
- Destination frame identifier
- Interaction label
- Navigation type

Default configuration:

| Property | Default Value |
|---|---|
| Label | `On Tap` |
| Type | `navigate` |

### Design System Management

Projects include theme configuration and a design-system locking mechanism to support consistent design decisions across screens.

- Project-level theme settings
- Design-system locking mechanism
- Consistent design decisions across screens
- Foundation for reusable design-system libraries

### Interactive Workspace

The application includes libraries that provide the foundation for an interactive visual design environment.

- Drag-and-drop interactions
- Resizable design elements
- Zoom functionality
- Pan functionality
- Interactive workspace management

### Rendering and Export Infrastructure

The project includes supporting infrastructure for rendering, visualization, and output generation.

- Puppeteer and Chromium for browser automation
- jsPDF for PDF generation
- Chart.js for data visualization
- Shiki for syntax highlighting

---

## System Architecture

Creovo follows a modular full-stack architecture built on the Next.js framework.

The application is organized into separate layers for user interface rendering, feature logic, authentication, AI integrations, background processing, and database operations.

### High-Level Architecture

```mermaid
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
```

### Architecture Components

| Layer | Responsibility | Technologies |
|---|---|---|
| Presentation Layer | Interface rendering and user interactions | Next.js, React, TypeScript, Tailwind CSS |
| Component Layer | Reusable UI components and interactive building blocks | Radix UI, dnd-kit, react-rnd |
| Feature Layer | Independent application feature modules | React, TypeScript |
| Application Layer | Application logic and service communication | Next.js |
| AI Integration Layer | AI model and provider integrations | OpenAI SDK, Vercel AI SDK, OpenRouter |
| Background Processing Layer | Event-driven and background workflows | Inngest, Inngest Realtime |
| Data Layer | Database operations and persistence | Prisma, MongoDB |
| Authentication Layer | User authentication | Kinde Auth |

---

## Database Architecture

Creovo uses **MongoDB** as its database and **Prisma ORM** for structured database access.

The current database schema contains three primary models:

- `Project`
- `Frame`
- `Connection`

### Entity Relationship Diagram

```mermaid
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
        String id PK
        String projectId FK
        ObjectId fromId
        ObjectId toId
        String label
        String type
    }
```

### Project Model

The `Project` model represents an individual application design workspace.

| Field | Description |
|---|---|
| `id` | Unique project identifier |
| `userId` | Project owner's user identifier |
| `name` | Project name |
| `theme` | Project theme configuration |
| `designSystemLocked` | Design-system lock state |
| `thumbnail` | Project thumbnail |
| `createdAt` | Creation timestamp |
| `updatedAt` | Last modification timestamp |

A project can contain multiple frames and navigation connections.

### Frame Model

The `Frame` model represents an individual screen within a project.

| Field | Description |
|---|---|
| `id` | Unique frame identifier |
| `title` | Screen title |
| `htmlContent` | HTML representation of the frame |
| `projectId` | Parent project identifier |
| `createdAt` | Creation timestamp |
| `updatedAt` | Last modification timestamp |

Each frame belongs to a project. Deleting its parent project also deletes its associated frames through the configured cascade relationship.

### Connection Model

The `Connection` model represents relationships between screens.

| Field | Description |
|---|---|
| `id` | Unique connection identifier |
| `projectId` | Associated project |
| `fromId` | Source frame identifier |
| `toId` | Destination frame identifier |
| `label` | Interaction label |
| `type` | Connection type |

The default connection label is `On Tap`, and the default connection type is `navigate`.

---

## Technology Stack

### Frontend

| Technology | Purpose |
|---|---|
| Next.js 16 | Full-stack React framework |
| React 19 | UI development |
| TypeScript 5 | Static typing |
| Tailwind CSS 4 | Styling |
| Radix UI | Accessible UI primitives |
| Lucide React | Icon library |
| Sonner | Toast notifications |
| next-themes | Theme management |

### State Management and Data Handling

| Technology | Purpose |
|---|---|
| TanStack React Query | Server-state management |
| React Context | Shared application state |
| Axios | HTTP requests |
| Zod | Schema validation |
| date-fns | Date manipulation |

### AI and Model Integration

| Technology | Purpose |
|---|---|
| OpenAI SDK | AI model integration |
| Vercel AI SDK | AI application infrastructure |
| OpenRouter Provider | Access to OpenRouter models |

### Backend and Authentication

| Technology | Purpose |
|---|---|
| Next.js | Application server and routing |
| Kinde Auth | Authentication |
| Inngest | Background workflows |
| Inngest Realtime | Realtime workflow infrastructure |

### Database

| Technology | Purpose |
|---|---|
| MongoDB | NoSQL database |
| Prisma 6 | ORM |
| Prisma Client | Database queries |

### Interactive Design and Rendering

| Technology | Purpose |
|---|---|
| dnd-kit | Drag-and-drop interactions |
| react-rnd | Resizable and draggable components |
| react-zoom-pan-pinch | Zoom and pan functionality |
| Chart.js | Data visualization |
| React Chart.js 2 | React chart integration |
| Puppeteer | Browser automation |
| Chromium | Browser runtime |
| jsPDF | PDF generation |
| Shiki | Syntax highlighting |

### Development Tools

| Technology | Purpose |
|---|---|
| ESLint 9 | Code linting |
| npm | Package management |
| PostCSS | CSS processing |
| Prisma CLI | Database tooling |

---

## Project Structure

```text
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
```

---

## Getting Started

Follow these steps to set up Creovo locally.

### Prerequisites

Make sure you have the following installed:

- Node.js
- npm
- MongoDB database
- Required authentication and AI provider credentials

### Installation

#### 1. Clone the Repository

```bash
git clone https://github.com/nazish-16/creovo.git

cd creovo
```

#### 2. Install Dependencies

```bash
npm install
```

### Environment Configuration

Create a `.env` file in the root directory.

Configure the database connection:

```env
DATABASE_URL="your_mongodb_connection_string"
```

Add any additional environment variables required by the authentication, AI, and background processing integrations.

Refer to their usage in the source code for the exact environment variable names.

### Generate Prisma Client

```bash
npx prisma generate
```

### Run Development Server

```bash
npm run dev
```

Open your browser and navigate to:

```text
http://localhost:3000
```

---

## Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start development server |
| `npm run build` | Build production application |
| `npm run start` | Start production application |
| `npm run lint` | Run ESLint |
| `npx prisma generate` | Generate Prisma Client |

Prisma Client generation is also configured as an npm post-install script.

---

## Design and Engineering Principles

### Modularity

Features are separated into dedicated modules to keep application functionality organized, maintainable, and easier to extend.

### Reusability

Shared components and utilities reduce duplication and help maintain consistent application behavior.

### Type Safety

TypeScript and Zod provide a foundation for strongly typed application logic and data validation.

### Structured Data

The Project, Frame, and Connection models provide a clear structure for organizing application designs and screen relationships.

### Extensibility

AI integrations and background processing infrastructure provide a foundation for introducing additional intelligent workflows.

---

## Future Scope

Creovo is designed with room for further development and expansion.

Potential future improvements include:

- [ ] Natural-language-to-mobile-design generation
- [ ] AI-powered wireframe creation
- [ ] Automated screen and component generation
- [ ] Interactive user-flow visualization
- [ ] Reusable design-system libraries
- [ ] Collaborative design workspaces
- [ ] Design versioning and history
- [ ] Exporting designs into developer-friendly formats
- [ ] Generating frontend code from approved designs
- [ ] Advanced prototyping and screen interactions

These are potential extensions to the platform rather than claims about currently implemented functionality.

---

## Current Project Status

Creovo is a personal development project that was paused during development due to limited AI API credits.

The repository remains available as a demonstration of the application's architecture, implementation, and technical direction.

---

## Contributing

Contributions, suggestions, and improvements are welcome.

If you would like to contribute:

1. Fork the repository.
2. Create a feature branch.
3. Make your changes.
4. Test your implementation.
5. Submit a pull request.

### Create a Feature Branch

```bash
git checkout -b feature/your-feature
```

### Commit Your Changes

```bash
git add .

git commit -m "Add your feature"
```

### Push Your Changes

```bash
git push origin feature/your-feature
```

---

## Acknowledgements

Creovo is built upon the work of several open-source projects and developer tools, including:

- [Next.js](https://nextjs.org/)
- [React](https://react.dev/)
- [MongoDB](https://www.mongodb.com/)
- [Prisma](https://www.prisma.io/)
- [OpenAI](https://openai.com/)
- [Vercel AI SDK](https://ai-sdk.dev/)
- [OpenRouter](https://openrouter.ai/)
- [Inngest](https://www.inngest.com/)
- [Kinde](https://kinde.com/)
- [Radix UI](https://www.radix-ui.com/)
- [Tailwind CSS](https://tailwindcss.com/)

---

## License

Please refer to the repository for licensing information.

---

## Creovo

**From Ideas to Intelligent Interfaces.**

An exploration of AI-powered mobile application design, interactive workspaces, and intelligent design systems.

[GitHub Repository](https://github.com/nazish-16/creovo)
