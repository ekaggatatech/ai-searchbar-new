# HourMaker AI Search Bar

An AI-powered search and navigation assistant for the HourMaker
application. It helps users find pages, buttons, and available
operations through natural-language requests instead of relying only on
exact menu names.

The project combines automatic UI capability discovery with NVIDIA
Nemotron. The frontend discovers available capabilities, the backend
asks the model to select the best match, and the frontend navigates to
or highlights the selected item.

> **Safety:** The assistant selects and highlights capabilities. It does
> not automatically click buttons or complete sensitive operations.

------------------------------------------------------------------------

## Tech stack

  Layer        Technology
  ------------ --------------------------------------------------------
  Frontend     React, Vite, JavaScript
  Backend      Node.js, Express
  AI           NVIDIA Nemotron
  AI SDK       OpenAI JavaScript SDK using NVIDIA's compatible API
  Discovery    DOM scanning, page catalogue, background page scanning
  Middleware   CORS, Express rate limiting, dotenv

## Getting started

### Prerequisites

-   Node.js and npm
-   NVIDIA API key with access to the configured model

### 1. Clone the repository

``` bash
git clone <your-repository-url>
cd hourmaker-ai-search
```

### 2. Install backend dependencies

``` bash
cd backend
npm install
```

### 3. Configure environment variables

Create `backend/.env`:

``` env
PORT=5000
NVIDIA_API_KEY=your_nvidia_api_key
```

The assistant service reads `NVIDIA_API_KEY` from the environment. The
model is configured in the assistant service:

``` text
nvidia/nemotron-3-ultra-550b-a55b
```

Never commit `.env` or expose the API key in frontend code.

### 4. Start the backend

Use the development script defined in `backend/package.json`:

``` bash
npm run dev
```

If no development script exists, use the start script configured by the
project:

``` bash
npm start
```

The backend defaults to `http://localhost:5000`.

### 5. Start the frontend

Open a second terminal:

``` bash
cd frontend
npm install
npm run dev
```

Vite commonly serves the frontend at `http://localhost:5173`. The
backend CORS allowlist must include the exact frontend origin being
used.

## Backend endpoints

  Endpoint                Purpose
  ----------------------- --------------------------------------
  `GET /`                 Backend status and endpoint overview
  `GET /health`           Health check
  `/api/ai`               AI-related API routes
  `/api/assistant/chat`   Natural-language assistant endpoint
  `/api/documents`        Document API routes

------------------------------------------------------------------------

## How the system works

``` text
User enters a natural-language request
                  |
                  v
          React search bar
                  |
                  v
       Discover available capabilities
       - Current-page controls
       - Known application pages
       - Background-scanned pages
                  |
                  v
       Build structured capability list
                  |
                  v
       POST /api/assistant/chat
                  |
                  v
       Express assistant route
                  |
                  v
       Assistant service + tool registry
                  |
                  v
       NVIDIA Nemotron interprets intent
                  |
                  v
       Select an exact capability ID
                  |
                  v
       Backend validates the selection
                  |
                  v
       Frontend navigates or highlights
                  |
                  v
       User reviews and clicks if needed
```

### 1. Natural-language understanding

The frontend sends the user's query and available capabilities to the
assistant endpoint. Nemotron is instructed to match by meaning, not only
exact words.

For example, "I want to see the staff list" may match a capability
labelled "Employees", provided that capability is available in the
supplied list.

### 2. Automatic capability discovery

The discovery layer collects information about supported interactive
elements, such as buttons, links, elements with `role="button"`, and
other controls supported by the scanner.

Metadata can include an element ID, visible label, description,
category, page, visibility, enabled state, and risk information.

### 3. Background page scanning

The page-scanning layer maintains information about application pages
beyond the currently visible page. This helps the assistant find
capabilities located elsewhere in the application.

Scanning depends on the page being accessible to the scanner. Controls
rendered only after an interaction may not be discovered until they
become visible.

### 4. NVIDIA Nemotron capability selection

The backend prepares a list of validated capabilities and sends it to
NVIDIA's OpenAI-compatible chat completions API.

The model is instructed to: - Understand the user's intention. - Select
only from supplied capabilities. - Return the exact capability ID. -
Never invent unavailable pages or actions. - Return no match when no
capability is appropriate.

The backend validates the selected ID and intent before returning the
result.

### 5. Navigation and highlighting

For a page request, the frontend navigates to the selected page. For an
action request, it locates and highlights the matching control when
available. The user performs the actual click.

------------------------------------------------------------------------

## Assistant modes

  Mode       Purpose                          Expected capability
  ---------- -------------------------------- ---------------------
  `route`    Find the most appropriate page   `page`
  `action`   Find a button or operation       `action`

The backend checks the expected capability type for each mode. A page
cannot be returned as an action, or vice versa.

## Tool registry

The backend tool registry exposes supported capabilities to the
assistant.

The assistant service: 1. Reads registered tools from the registry. 2.
Finds the `select_capability` tool declaration. 3. Supplies that
declaration to NVIDIA. 4. Parses the model's tool call. 5. Checks the
requested ID against the validated capability list. 6. Executes the
selection tool only after validation.

The selection tool identifies a capability. It is not permission to
execute arbitrary application operations.

## High-level architecture

``` text
React + Vite frontend
    |
    | Search query + discovered capabilities
    v
Node.js + Express backend
    |
    +--> Assistant routes and service
    |       |
    |       +--> Tool registry
    |       |
    |       +--> NVIDIA Nemotron API
    |
    +--> AI routes
    |
    +--> Document routes
```

## Project structure

High-level layout (confirm exact filenames against the current
repository):

``` text
hourmaker-ai-search/
├── frontend/
│   └── src/
│       ├── components/
│       ├── services/
│       └── ...
│
├── backend/
│   ├── src/
│   │   ├── routes/
│   │   │   ├── aiRouter.js
│   │   │   ├── assistantRouter.js
│   │   │   └── documentRoutes.js
│   │   ├── tools/
│   │   │   ├── toolRegistry.js
│   │   │   └── navigationTools.js
│   │   ├── services/
│   │   │   └── assistantService.js
│   │   └── server.js
│   ├── .env.example
│   └── package.json
│
└── README.md
```

### Important backend files

  -----------------------------------------------------------------------
  File                                Responsibility
  ----------------------------------- -----------------------------------
  `server.js`                         Express setup, CORS, rate limits,
                                      route mounting and startup

  `assistantService.js`               NVIDIA client, prompt, capability
                                      validation and model interaction

  `toolRegistry.js`                   Registers tools available to the
                                      assistant

  `navigationTools.js`                Registers
                                      navigation/capability-selection
                                      tools

  `assistantRouter.js`                Assistant API routes

  `aiRouter.js`                       General AI API routes

  `documentRoutes.js`                 Document API routes
  -----------------------------------------------------------------------

## Security notes

-   Store the NVIDIA API key only in `backend/.env`.
-   Never put private API keys in frontend code.
-   Keep `.env` out of Git; commit only a placeholder `.env.example`.
-   Restrict CORS to the frontend origins used by your environment.
-   Keep API rate limiting enabled.
-   Validate capability IDs on the backend; do not trust model output
    without checking it.
-   Require user confirmation for sensitive operations.
-   Do not log API keys or other secrets.

Example `.gitignore` entries:

``` gitignore
node_modules/
.env
.env.*
!.env.example
```

## Current behavior and limitations

-   The assistant can select only capabilities supplied to it.
-   Background scanning may not discover hidden, conditionally rendered,
    or interaction-dependent controls.
-   A selected action is highlighted; the assistant does not
    automatically click it.
-   Navigation intent is different from querying live business data. For
    example, answering "Who is absent today?" with employee names
    requires a separate, authorized data-query implementation.
-   Document Q&A and employee-management operations depend on the
    corresponding routes, tools, permissions, and integrations being
    configured.

## Troubleshooting

### `NVIDIA_API_KEY is missing`

-   Confirm `.env` exists inside `backend/`.
-   Check that the variable is named exactly `NVIDIA_API_KEY`.
-   Verify the key and restart the backend after editing `.env`.

### CORS blocked origin

-   Check the exact frontend URL printed by Vite.
-   Add that origin to the backend `allowedOrigins` set.
-   Restart the backend.

### `select_capability` tool is not registered

-   Check the tool registry.
-   Confirm the navigation tools module is imported.
-   Confirm the registry contains `select_capability` with an `execute`
    function and valid parameters.

### No result found

-   Confirm the requested page or control is included in the capability
    list.
-   Check whether the control is visible and enabled.
-   Check the assistant mode (`route` or `action`).
-   Review backend logs for NVIDIA API or capability-validation errors.

## Development notes

When adding a searchable button or operation:

1.  Make sure it is discoverable by the scanner or registered in the
    capability catalogue.
2.  Give it a clear label and description.
3.  Add useful keywords or metadata where supported.
4.  Assign a stable, unique ID.
5.  Ensure the backend validates the capability.
6.  Test natural-language variations and no-match behavior.

When adding a page, include it in the page catalogue/background scanning
flow and ensure the frontend can navigate to its identifier.

------------------------------------------------------------------------

## Summary

HourMaker AI Search Bar combines automatic interface discovery with
NVIDIA Nemotron-powered natural-language understanding. The frontend
discovers available pages and controls, the backend asks the AI to
interpret the request and validates its selection, and the frontend
navigates to or highlights the selected capability.

The design separates discovery, AI interpretation, backend validation,
and user-confirmed interaction.
