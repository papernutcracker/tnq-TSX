# React + TypeScript + Vite + shadcn/ui

This is a template for a new Vite project with React, TypeScript, and shadcn/ui.

## Running the notes app

Install dependencies with `npm install`, then run both the Vite app and the local
JSON API with:

```bash
npm run dev:all
```

The app is available at `http://localhost:5173` and the notes API at
`http://localhost:3000/notes`. The API reads and persists notes in `db.json`.

## Adding components

To add components to your app, run the following command:

```bash
npx shadcn@latest add button
```

This will place the ui components in the `src/components` directory.

## Using components

To use the components in your app, import them as follows:

```tsx
import { Button } from "@/components/ui/button"
```
