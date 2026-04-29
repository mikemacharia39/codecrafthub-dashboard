# CodeCraftHub Dashboard

A lightweight, single-page Learning Management Platform for tracking personal courses and study goals. Built with plain HTML, CSS, and vanilla JavaScript — no build tools or frameworks required.

## Features

- **Add courses** with name, description, target date, and status
- **Edit courses** via an inline modal dialog
- **Delete courses** with a confirmation prompt
- **Stats bar** showing totals by status (Not Started / In Progress / Completed)
- **Status badges** with colour-coded visual indicators
- **Toast notifications** for all CRUD operations
- **Form validation** with inline field-level error messages
- **Responsive layout** that works on mobile and desktop
- **Loading & empty states** for a polished UX

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Markup | HTML5 |
| Styling | Vanilla CSS (CSS custom properties, Grid, Flexbox) |
| Logic | Vanilla JavaScript (ES2017+, Fetch API) |
| Backend | REST API at `http://localhost:8080/api/courses` |

## Getting Started

### Prerequisites

A backend REST API running on `http://localhost:8080` that exposes the following endpoints:

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/courses` | List all courses |
| POST | `/api/courses` | Create a course |
| PUT | `/api/courses/:id` | Update a course |
| DELETE | `/api/courses/:id` | Delete a course |

### Running the frontend

Because the page fetches from a local API, open it through a local HTTP server rather than via `file://`:

```bash
# Python 3
python3 -m http.server 3000

# Node.js (npx)
npx serve .
```

Then open `http://localhost:3000` in your browser.

## Course Data Shape

```json
{
  "id": 1,
  "name": "Introduction to Java",
  "description": "Brief description of the course",
  "target_date": "2025-12-31",
  "status": "In Progress",
  "created_at": "2025-04-01T10:00:00Z"
}
```

Valid `status` values: `Not Started`, `In Progress`, `Completed`.

## Project Structure

```
codecrafthub-dashboard/
└── index.html   # entire application (markup + styles + logic)
```

## Configuration

The API base URL is defined at the top of the `<script>` block in `index.html`:

```js
const API_BASE = 'http://localhost:8080/api/courses';
```

Change this value to point to your backend environment.

## Browser Support

Any modern browser that supports ES2017+ and the Fetch API (Chrome 66+, Firefox 60+, Safari 12+, Edge 79+).
