## First login

Memos manages its own user accounts and is not connected to the YunoHost user directory or SSO.

The **first account you create** on the sign-up page automatically becomes the host (administrator) of the instance. Create it right after installation, ideally before making the app public.

## Access control

By default the app is installed with the `visitors` permission, so the sign-up page is reachable by anyone. If you only want specific YunoHost users to reach it, change the "Visitors" access on the app permission in the YunoHost admin (Apps > Memos > Manage app permissions). You can also disable user sign-up from Memos' own settings after creating your account.

## Data

- Binary: `/var/www/memos/`
- Data (SQLite database and uploaded attachments): `/home/yunohost.app/memos/`

Both are included in YunoHost backups.
