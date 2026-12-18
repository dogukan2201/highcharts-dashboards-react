<div align="center">

# Highcharts Dashboards × React

**An interactive, editable data dashboard with synced KPIs, charts and a data grid, plus layout save and restore.**

[**Live demo →**](https://highchart-dashboard.vercel.app)

![React](https://img.shields.io/badge/React_19-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Highcharts](https://img.shields.io/badge/Highcharts_Dashboards-1A1A2E?style=flat-square&logo=highcharts&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS_4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Vite](https://img.shields.io/badge/Vite_7-646CFF?style=flat-square&logo=vite&logoColor=white)

</div>

---

## Overview

A React + TypeScript integration of **Highcharts Dashboards**. One JSON data connector (micronutrient content of foods) feeds every component, so hovering, zooming or hiding data in one view updates the others.

## Screenshots

![Vitamin A and iron KPIs, two column charts and the shared food data grid](docs/highcharts.jpg)

## Features

- **KPI cards** for Vitamin A and Iron against the daily recommended dose
- **Two column charts** and an **editable DataGrid**, all bound to the same data connector
- **Cross-component sync**: highlight, visibility and axis extremes stay in step across views
- **Edit mode**: rearrange and configure components directly in the browser
- **Save / restore layout**: export the current dashboard configuration to `localStorage` and import it back
- **Reset** to the default layout in one click
- Clean component lifecycle (the board is destroyed and re-created safely in React)

## Tech Stack

| Area | Tools |
| --- | --- |
| UI | React 19, TypeScript, Tailwind CSS 4 |
| Charts | Highcharts 12, `@highcharts/dashboards` (Layout module, DataGrid) |
| Build & Deploy | Vite 7, Vercel |

## Getting Started

```bash
git clone https://github.com/dogukan2201/highchartDashboard.git highcharts-dashboards-react
cd highcharts-dashboards-react
npm install
npm run dev
```

| Script | Description |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Type-check and build for production |
| `npm run preview` | Preview the production build |

## Author

**Doğukan Öztürk** · [dogukanozturk.net](https://www.dogukanozturk.net) · [LinkedIn](https://www.linkedin.com/in/dogukan-ozturk-862497221/)
