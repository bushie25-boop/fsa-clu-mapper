# FSA CLU Mapper

Match FSA Common Land Unit (CLU) field boundaries against as-planted and harvested maps.

## What It Does

- Upload or fetch FSA CLU GeoJSON boundary data
- Import as-planted / harvested field maps
- Overlay and match fields by geometry or attribute
- Export matched results for reporting

## Stack

- **Frontend:** React + TypeScript + Vite
- **Backend:** Node.js + Express
- **Database:** PostgreSQL (Drizzle ORM)
- **Maps:** Leaflet / MapLibre
- **Deployment:** Replit

## Getting Started

```bash
npm install
npm run dev
```

## Project Structure

```
client/       React frontend
server/       Express API
shared/       Shared types & schemas
db/           Drizzle schema + migrations
```

## Related

- Live app: https://farm-map-link.replit.app/
- Company: B&B Agrisales, Fountain City, WI
