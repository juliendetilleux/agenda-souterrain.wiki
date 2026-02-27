# Agenda Souterrain — Wiki

**Agenda Souterrain** is a collaborative, self-hosted calendar application built with **FastAPI** (Python) and **React** (TypeScript).

> Version: **2.0.0** | License: Private | [Live App](https://agenda-souterrain.pages.dev)

---

## Table of Contents

### Getting Started
- [[Installation & Setup]]
- [[Environment Variables]]
- [[Docker Development]]

### Architecture
- [[Project Structure]]
- [[Backend Architecture]]
- [[Frontend Architecture]]
- [[Database Schema]]

### Features
- [[Authentication & Security]]
- [[Permission System]]
- [[Calendar Management]]
- [[Event System]]
- [[Sharing & Access Links]]
- [[Groups & Invitations]]
- [[Comments & Attachments]]
- [[Tags & Custom Fields]]
- [[Translations]]
- [[PWA & Mobile]]

### API Reference
- [[API Overview]]
- [[Auth Endpoints]]
- [[Calendar Endpoints]]
- [[Event Endpoints]]
- [[Sharing Endpoints]]
- [[Admin Endpoints]]

### Deployment
- [[CI/CD Pipelines]]
- [[Deployment Guide]]

### Contributing
- [[Development Workflow]]
- [[Testing Strategy]]

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | FastAPI, SQLAlchemy (async), Alembic, Pydantic v2 |
| Frontend | React 18, TypeScript 5.5, Vite, TailwindCSS |
| Calendar UI | FullCalendar (month/week/day/list/year views) |
| State | Zustand (client), React Query v5 (server) |
| Database | PostgreSQL 15 (Neon) |
| Auth | JWT (HTTP-only cookies), bcrypt |
| Email | Resend |
| Translation | LibreTranslate / MyMemory / Lingva |
| Maps | Leaflet + react-leaflet |
| Icons | Lucide React |
| i18n | i18next (fr, en, nl, de) |
| Deploy | Render (backend), Cloudflare Pages (frontend) |
| CI/CD | GitHub Actions |
