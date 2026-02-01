# Money App (WordPress Theme)

This is a **theme-only** money management app+UI.

## Install
1. Upload the `money-app` folder to `/wp-content/themes/`
2. Activate **Money App** from Appearance → Themes
3. Visit the site frontend. If not logged in, you'll be redirected to:
   - `/?ma_auth=login`

## URLs
- Login: `/?ma_auth=login`
- Register: `/?ma_auth=register`
- Forgot: `/?ma_auth=forgot`
- Reset: `/?ma_auth=reset&key=...&login=...`
- App tabs: `/?tab=home|lists|add|zakat|settings`

Lists filter:
- `/?tab=lists&lm=1&ly=2024&lt=income`

## Notes
- DB tables are created on theme activation (and auto-checked on init):
  - `wp_ma_accounts`
  - `wp_ma_transactions`
  - `wp_ma_zakat`
- Non-admin users:
  - cannot access `/wp-admin` (redirected to frontend)
  - admin bar is hidden

## Categories (Income breakdown)
To make Home → **Income breakdown** match your sources, use these categories (case-insensitive):
- Self income
- From father
- Gift as income
- Other (anything else)
