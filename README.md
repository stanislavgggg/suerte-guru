# Suerte Guru landing (ES)

Static Meta landing for the Suerte Guru Telegram channel. Zero-dependency Node server, same setup as the Lucky Guru landing.

## Railway variables
- `TG_LINK` (required): Telegram invite link for this campaign
- `KEITARO_POSTBACK_URL`: Keitaro postback URL without parameters; each button click sends `subid` + `status=lead` once
- `BONUS_CODE` (optional): code shown with a copy button; leave empty to hide the code block
- `GTM_ID`, `META_PIXEL_ID` (optional). Leave `META_PIXEL_ID` empty when Keitaro sends Lead to Facebook via Conversions API, otherwise Lead is counted twice.

## Keitaro
Flow redirect: `https://<railway-domain>/?subid={subid}`. Campaign with the Facebook source template plus the Facebook Conversions integration (lead to Lead).

## After Black Friday
Delete the `#BlackFriday` badge line in `public/index.html`, and update the offers block and the sticky bar text.
