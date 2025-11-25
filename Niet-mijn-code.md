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