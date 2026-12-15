# feature-placement-map

Where does each basic feature live? Auth, files, notifications, billing, search, admin, jobs.

Auth/identity: generic subdomain — framework/IdP (ABP Identity, Keycloak, Auth0), your domain stores only user ID + business profile. Files: object storage + metadata row, never blobs in the main DB by default. Notifications: own module, consumes integration events, templates+channels inside it. Billing: core if pricing is your edge, otherwise Stripe/Paddle + local ledger mirror. Search: projection module fed by events. Admin: read models over public contracts, never direct table access across modules. Background jobs: application-layer handlers triggered by outbox/scheduler, idempotent. Audit: append-only table/events in the owning context. Multi-tenancy: tenant ID on every aggregate + enforced filter/RLS, decided day one.

## Verification
- Evidence named for every claim; assumptions labelled.
- Ripple report + council decision recorded before irreversible choices.
- Boundary gates green in CI before merge.
