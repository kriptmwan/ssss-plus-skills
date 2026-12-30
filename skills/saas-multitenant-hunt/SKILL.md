# SaaS multi-tenant hunt (user tip, 14 Dec 2026)
3-account matrix A1 owner OrgA / A2 viewer OrgA / B1 owner OrgB (only where program allows multiple test accounts; default rule: skip core 2-account programs unless user approves).
Cross-tenant: swap org/workspace header+body with other tenant token; export/report/scheduled-job ownership recheck; global search/autocomplete/mention leak.
RBAC: invite role mass-assignment, self role update, zombie session/API key after removal/downgrade, seat-limit race.
SSO auto-join domain claim unverified; webhook/import SSRF.
GraphQL: introspection/Clairvoyance, nested-resolver BOLA under own root, alias overloading OTP, batch race, persisted-query raw query fallback.
REST drift: GraphQL-denied action retried on REST twin and vice versa; old/internal versions; JSON type confusion workspace_id array / role $ne; content-type switch; mass assignment from GET /me fields.
