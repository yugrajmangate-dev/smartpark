# SmartPark

Front end for a parking app in Hinjewadi Phase 1, Pune. Drivers see free spots on a map and reserve one; an admin sees
occupancy, revenue and incidents.

**Status:** prototype. The pages run on sample data from `src/lib/mockData.ts`. Sign-in, a real database and payments
are not connected yet, so `/admin` is open to anyone.

Built with Next.js, TypeScript, Tailwind CSS, Framer Motion, Recharts, Zustand and TomTom Maps.

## Run it

```bash
npm ci
cp .env.example .env.local   # then fill in the values
npm run dev                  # http://localhost:3000
npm run build
```

The map needs `NEXT_PUBLIC_TOMTOM_API_KEY` from developer.tomtom.com. The Firebase values are only needed once sign-in is connected.

## Pages

| Page | What it shows |
|---|---|
| `/` | Landing page |
| `/dashboard` | Map, parking lots, reservation form with cost, incident report |
| `/admin` | Occupancy and revenue charts, lots, incidents |

## Next steps

- Connect sign-in. The hook is ready in `src/hooks/useAuth.tsx`, but no page uses it yet.
- Replace the sample data with Firestore, and lock a slot while it is being booked.
- Add the lot manager page and payments.

## More

- [Architecture and design](docs/FRONTEND_ARCHITECTURE.md)
- [Component examples](docs/COMPONENT_GUIDE.md)
- [Testing checklist](docs/TESTING_CHECKLIST.md)
- [Deployment checklist](docs/DEPLOYMENT_CHECKLIST.md)
