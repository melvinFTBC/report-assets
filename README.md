# report-assets

Public hosting for the ThinkVAL report design-system stylesheet, served via jsDelivr.

- `marketing/css/report.css` — canonical report stylesheet (mirror of the in-repo skill copy).
- CDN URL (pinned): `https://cdn.jsdelivr.net/gh/melvinFTBC/report-assets@v1/marketing/css/report.css`

Why this exists: the VAL Drive HTML preview injects a Content-Security-Policy whose
`style-src` allows `cdn.jsdelivr.net` but not S3, so report HTML linking the S3 copy
renders unstyled in-app. jsDelivr is on the allow-list. On a design change: edit the
CSS, commit, move the `v1` tag (or cut `v2`) and bump the ref in the report template.
