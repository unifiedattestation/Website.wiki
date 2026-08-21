# Public Device Registry

## Overview
- Public, unauthenticated, read-only API + portal page for browsing devices and builds registered on this backend.
- Portal page: `/devices` (list) and `/devices/:slug` (detail) — no login required.
- Only active/trusted data is exposed: disabled device families, disabled builds, and revoked certificates are never returned.
- Never exposes private key material — only public serial numbers and root-cert URLs.

## List devices
**Request**
```
GET /api/v1/devices?search=&page=&pageSize=
```
- `search` — optional, free-text, matched case-insensitively against manufacturer, brand, model, codename, slug, and the OEM organization name.
- `page` — default `1`.
- `pageSize` — default `20`, max `100`.

**Response**
```
{
  items: [{ slug, manufacturer, brand, model, codename, name, enabled, createdAt, oemOrgName }],
  page, pageSize, total, totalPages
}
```

## Device detail
**Request**
```
GET /api/v1/devices/:slug
```
- `slug` — the human-readable `manufacturer-codename` identifier shown in the list (e.g. `google-husky`). Assigned once at device-family creation and immutable afterward.

**Response**
```
{
  slug, manufacturer, brand, model, codename, name, enabled, createdAt, oemOrgName,
  certificate: {
    rsaLeafSerialHex, rsaIntermediateSerialHex,
    ecdsaLeafSerialHex, ecdsaIntermediateSerialHex,
    authority: { name, rootCertificatesUrl }
  } | null,
  builds: [{ buildFingerprint, verifiedBootKeyHex, verifiedBootHashHex, osVersionRaw, minOsPatchLevelRaw, createdAt }]
}
```
- `404 NOT_FOUND` if the slug doesn't exist or the device family is disabled.
- `certificate` is `null` if the device has no active (non-revoked) leaf certificate yet — a valid, expected state, not an error.
- `certificate` reflects only the single most-recently-created non-revoked entry, even if older ones exist.
- `authority.rootCertificatesUrl` is `${authority.baseUrl}/root` — the same convention this backend uses internally to fetch any authority's root bundle.

## Scope rules
- List: only `DeviceFamily.enabled == true`.
- Detail `builds`: only `BuildPolicy.enabled == true`.
- Detail `certificate`: only `DeviceEntry.revokedAt == null`, most recent.

## Rate limiting
- 120 requests / 60s per IP, shared across list and detail.
- `429` on excess, same error shape as other endpoints: `{ code: "FORBIDDEN", message: "Rate limit exceeded" }`.

## Notes
- No authentication, no API secret — this is meant to be crawled/browsed openly.
- CORS is open (same global policy as the rest of the backend).
