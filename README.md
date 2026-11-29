**English** · [Português](README.pt-BR.md)

# SEA Tecnologia

**A React + TypeScript employee management screen (CRUD) built from a Figma prototype, backed by a json-server mock API.**

![Status: completed](https://img.shields.io/badge/status-completed-16a34a)
![Challenge: SEA Tecnologia hiring process (2023)](https://img.shields.io/badge/challenge-SEA%20Tecnologia%20hiring%20process%20%C2%B7%202023-2563eb)
![React + TypeScript](https://img.shields.io/badge/React%20%2B%20TypeScript-3178c6)

![Employees page](./images/main.png)

## Goal

This was a technical challenge for **SEA Tecnologia's hiring process** (May 2023). The task was to build the employees page from a [Figma prototype](https://www.figma.com/file/gGePjuPTHdH7pISofjrzxB/Desafio-React?type=design&node-id=8-8&t=FX1K5qxoaUjWtxu8-0): list the employees of several companies and create, edit and delete them, with the form validated on the client.

The other pages in the sidebar (Home, History, Notifications, Organization, Profile) exist only to show the navigation working. They have no content.

## What it does

- Lists the companies from the API and lets you switch between them. Each company shows its description and its employees.
- **Creates, edits and deletes employees.** The form covers name, gender, CPF, RG, birth date, role, an active/inactive switch, a document file and a list of activities.
- Each activity can list the protective equipment (EPI) used for it, and shows the equipment's CA number.
- A **"Ver apenas ativos"** button filters the list to active employees.
- A switch marks the company's step as done (**"A etapa está concluída"**), which adds a "Concluído" badge to the company.

## Architecture

```
React app (CRA, port 3000)
  ├── pages/Workers    main screen: companies, list, form, delete modal
  ├── components/      form inputs, cards, sidebar
  └── store/           Redux Toolkit slice + async thunks (axios), redux-persist
        │
        ▼  REACT_APP_API (.env)
json-server  api/db.json  (port 8000)
  companies · workers · roles · activities · equipments · activitiesWorkers
```

On load, the app fetches every collection once and joins them in the Redux slice: workers by company, role names by `roleId`, and each worker's activities with their equipment.

## What I learned

- **Redux Toolkit** with `createSlice` and `createAsyncThunk`, handling `pending`/`fulfilled`/`rejected` for every request.
- Modeling relations on a flat mock API: a join collection (`activitiesWorkers`) between workers and activities, assembled on the client.
- **Formik + Yup** for a large form with nested, dynamic fields (activities, each with its own list of equipment), plus input masks for CPF and RG.
- Building custom components on top of **Ant Design** (modal, switch, date picker) and styling them with **SCSS** to match a Figma design.

## Looking back

- `updateCompany` sends `PUT /companies/:id` with only `isRegistrationDone`. json-server's `PUT` replaces the whole record, so this wipes the company's name and description in `db.json`. The UI hides it because the reducer merges the response into the old state. It should be a `PATCH`.
- The whole company list is saved with **redux-persist**, and `App` only fetches when the list is empty. After the first load the app never refetches, so changes made outside the browser don't show up.
- The uploaded document is saved as a `blob:` URL from `URL.createObjectURL`, which stops working after a page reload. Deleting an employee also leaves its `activitiesWorkers` rows behind.

## Stack

React 18 · TypeScript · Redux Toolkit · redux-persist · Formik · Yup · Ant Design · SCSS · axios · dayjs · react-input-mask · json-server

## Run locally

The API URL comes from the committed `.env` (`REACT_APP_API=http://localhost:8000`). Start the mock API first, from the project root:

```bash
npm install -g json-server
json-server api/db.json -p 8000
```

If you choose another port, update `.env` to match. Then start the app:

```bash
npm install
npm start     # http://localhost:3000
```

It was last updated with Node v22.12.0 and npm 10.9.0.
