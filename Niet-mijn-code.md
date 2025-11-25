# Niet mijn code — Steam login route

De route om via Steam in te loggen heb ik niet zelf geschreven.  
Ik heb deze gebaseerd op bestaande voorbeelden en documentatie over Steam OpenID-login, maar ik weet wél wat de code doet en hoe de flow werkt.

```js
// src/routes/auth/steam/+server.js
import { redirect } from '@sveltejs/kit';

export async function GET(event) {
  const origin = event.url.origin;

  const returnTo = `${origin}/auth/steam/return`;
  const realm = origin;

  const params = new URLSearchParams({
    'openid.ns': 'http://specs.openid.net/auth/2.0',
    'openid.mode': 'checkid_setup',
    'openid.return_to': returnTo,
    'openid.realm': realm,
    'openid.identity': 'http://specs.openid.net/auth/2.0/identifier_select',
    'openid.claimed_id': 'http://specs.openid.net/auth/2.0/identifier_select'
  });

  const steamOpenIdUrl =
    'https://steamcommunity.com/openid/login?' + params.toString();

  throw redirect(302, steamOpenIdUrl);
}
```
- Hier wordt de gebruiker naar de loginpagina van steam gestuurd.
```js
// src/routes/auth/steam/return/+server.js
import { redirect } from '@sveltejs/kit';

export async function GET(event) {
  const { url } = event;

  const claimedId = url.searchParams.get('openid.claimed_id');

  if (!claimedId) {
    throw redirect(302, '/?login=failed');
  }

  const match = claimedId.match(/\/id\/(\d+)$/);
  const steamId = match ? match[1] : null;

  if (!steamId) {
    throw redirect(302, '/?login=failed');
  }
  const redirectTo = `${url.origin}/?steamid=${steamId}`;
  throw redirect(302, redirectTo);
}
```
- Hier komt de gebruiker terug naar de pagina.
- Als het inloggen is gelukt dan komt er achter de url `/?steamid=${steamId}`
- Als het inloggen niet is gelukt dan komt er `/?login=failed` achter te staan.