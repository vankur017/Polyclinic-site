# Verma Polyclinic Website

A bilingual (English/Hindi), responsive React + Vite website for Verma Polyclinic, Matiha, Raebareli.

## Features
- English / Hindi language switch
- Responsive navigation and mobile menu
- Doctor profile and clinic information
- Services section
- Clinic timings and Google Maps embed
- WhatsApp appointment enquiry form (opens WhatsApp with a pre-filled message)
- Click-to-call links for both clinic phone numbers
- Uploaded clinic photos included in `public/images`

## Run locally

```bash
npm install
npm run dev
```

## Build for production

```bash
npm run build
npm run preview
```

## Deploy to Vercel

Import this folder/repository into Vercel. Framework preset: **Vite**. Build command: `npm run build`. Output directory: `dist`.

## Before publishing
- Confirm the clinic's exact map pin/address. The map links point to the coordinates 26.2126268, 81.2286119 (Matiha, Raebareli) rather than a named business pin; confirm these are the clinic's exact coordinates.
- Confirm clinic operating days; only the supplied 5–9 PM timing is displayed.
- Verify the doctor's qualification, registration number and previous affiliations against official records.
- Replace the illustrated doctor graphic with a high-quality, approved doctor portrait if available.
- Confirm both phone numbers and which one should receive WhatsApp appointment enquiries.
