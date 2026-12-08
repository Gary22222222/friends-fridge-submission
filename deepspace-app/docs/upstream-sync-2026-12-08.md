# December 8 source synchronization

The upstream `main` was reviewed through commit
`f19948309555e7c0eac8a029246d66dfb0fc3bdd`.
Changes since the previous upstream baseline `9f1e164` comprise two behaviors:

- **Friends notifications:** pending incoming invitations contribute to the
  Friends indicator alongside unread messages. This behavior was already
  present in the deployed DeepSpace application. Its existing two-account
  flow checks both receipt and acceptance; the upstream implementation does
  not replace the platform identity or realtime plumbing.
- **Food safety reminder:** the fridge now asks users to check expiration
  dates and signs of spoilage before using food. The reminder stays above
  the scrollable stock list, preserving the fixed cabinet size and both views.

The upstream expiration/spoilage change is a static reminder, not an
expiration-date field, scheduled alert, or automated safety classifier.
Inventory counts and photo suggestions cannot establish whether food is safe.

The migration keeps DeepSpace native authentication, existing inventory and
handoff transactions, paid-lookup safeguards, and the current data untouched.
It adds no new integration or data migration.

Validation and the exact deployed cloud commit are recorded outside the app
directory in the submission repository's `release/` evidence. Video production
files and personal preparation notes remain local and are not application code.

Local validation for this change: TypeScript and 38 unit tests passed; the
two-account sharing journey and fixed-size/scrollable inventory browser flows
both passed (2 tests, 21.0 seconds). The latter checks that the reminder stays
visible while stock scrolls. The first local run hit the development server's
cold-start timeout; these results are from the rerun after readiness.
