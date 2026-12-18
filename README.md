# Starlight custom heading ToC reproduction

Install with `npm ci`, then run `npm run build` and `npm run preview`. Open the site at desktop width and click **Résumé API** in the table of contents, or navigate directly to `/#api:résumé/v1`.

Expected: the target is reached and the entry is marked current. Observed: the target is reached, but the entry never gets `aria-current="true"`.
