# CarePulse

A healthcare appointment-management web application built with Next.js and Appwrite. This project demonstrates patient-facing workflows, administrative interfaces, and backend service integration.

[Developer Portfolio](https://amr-benshi.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/amrbenshi)

## Features

- Patient registration and appointment workflows
- Administrative appointment-management interface
- Form handling and schema validation
- Appwrite-backed patient and appointment actions
- Error monitoring integration with Sentry

## Tech Stack

Next.js 14 · React 18 · TypeScript · Tailwind CSS · Appwrite · React Hook Form · Zod · Sentry

## Project Structure

- `app/` — patient and admin routes, layouts, and pages
- `components/` — reusable UI and forms
- `lib/actions/` — patient and appointment server actions
- `types/` and `constants/` — shared definitions and configuration

## Getting Started

Install Node.js and npm using a version compatible with the project's dependencies.

```bash
git clone https://github.com/AmrBenshi/care-pulse.git
cd care-pulse
npm ci
npm run dev
```

Open http://localhost:3000 (or the URL printed by the development server).

### Environment configuration

Create a local `.env.local` file and configure an Appwrite project with the appropriate database, collections, and storage bucket. The Appwrite configuration references these variable names:

```dotenv
NEXT_PUBLIC_ENDPOINT=
PROJECT_ID=
API_KEY=
DATABASE_ID=
PATIENT_COLLECTION_ID=
DOCTOR_COLLECTION_ID=
APPOINTMENT_COLLECTION_ID=
NEXT_PUBLIC_BUCKET_ID=
```

These are empty placeholders, not working credentials. Keep server credentials private and never commit your environment file. Configure any additional services required by your deployment.

### Production build

```bash
npm run build
```

## Project Status and Limitations

This is a portfolio/learning project, not a certified clinical system. Use synthetic patient data only. Production use requires security, privacy, dependency, and compliance review.

The setup commands describe the repository's configured scripts; compatibility with current runtime versions and successful execution should be verified locally.

## Author

Maintained in the portfolio of **Amr Benshi** — Software Engineer / Full Stack Developer.

[GitHub](https://github.com/AmrBenshi) · [Portfolio](https://amr-benshi.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/amrbenshi)
