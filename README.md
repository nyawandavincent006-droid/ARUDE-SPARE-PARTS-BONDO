# ARUDE Motorcycle Spares – Version 2

A mobile-first motorcycle spare-parts shop and lightweight shop manager for ARUDE in Bondo, Siaya, Kenya.

## Development approach
- Build on the `arude-v2-build` branch first. Keep `main` and the current Netlify live site untouched until testing and owner approval.
- Customer-facing shop and staff manager are separate pages.
- Prioritize phone-friendly workflows because the shop owner primarily uses a phone.
- Keep the first version free to run and avoid paid APIs or services.

## Planned stages
1. Mobile-first shop manager prototype: inventory, cart/sale, sale history, CSV export, local browser save.
2. Separate customer shop page with product browsing and contact/order enquiry.
3. Add reliable shared storage, staff access and backups after selecting a free/appropriate backend and testing limits.
4. Test stock movements, receipts, returns/voids, reports, backup/restore, and phone layout.
5. Deploy to Netlify only after approval.

## Important prototype note
The first manager prototype stores its data in the current browser's localStorage. It is for UI/workflow testing, not shared multi-device or production data. Clearing browser data can erase it. Do not enter sensitive customer information.
