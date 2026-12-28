BOOK HAVEN 2.0 — CLOUD SETUP
1. Export backups from every existing device before updating.
2. Create a separate Supabase project; run setup.sql in SQL Editor. Enable email/password authentication.
3. Replace the five existing app files in your GitHub repository (same URL). Do not upload backup files or credentials. Reload online twice if old version appears.
4. On the device with your main library, open Settings > Cloud account. Enter project URL and publishable key, email and password. Create account, confirm email, then sign in. Choose to copy existing library when prompted. Check Synced status.
5. On other devices sign in with same details. Andrew creates his own account. No invites.
6. Test dummy entries on both devices and verify separate accounts cannot see each other.
Offline edits are stored locally and uploaded when online while app is open. Sync polls every 20 seconds. If both devices edit before syncing, sync pauses rather than overwriting. Export both backups; reconcile manually before resetting cloud data (no automatic merge or conflict resolution UI yet). Do not sign out with unsynced changes without exporting. Local-only library remains separate. Cloud cache and tokens are stored on device; use personal devices. Project admin can access data; not end-to-end encrypted. Live Supabase and iPhone behavior not tested.
