# Frontend Portal

## Roles
- **Admin**: manage users, federation, backend settings.
- **OEM**: device families, build policies, trust anchors, reports.
- **App Dev**: register apps, view reports, profile.

## OEM Portal
- Device Families: codename/model and enable/disable.
- Builds: buildFingerprint (name), boot key/hash, OS version/patch.
- Trust Anchors: register device anchor with leaf + intermediate serials.
- OEM Trust Anchor: generate/revoke OEM intermediates chained to backend root.
- Reports: failing devices grouped by scopedDeviceId.

## App Dev Portal
- Register app (projectId = packageName).
- Upload signer digest.
- View reports by app.

## Admin Portal
- Create/disable/delete users.
- Reset user passwords.
- Federation management.
