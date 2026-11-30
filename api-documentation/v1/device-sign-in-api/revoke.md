# Revoke (Sign Out)

The app's own **Sign out** (RFC 7009). A recognised refresh token signs its
whole device out: the grant, every refresh token of it, and its WebSocket, the
same as **Sign out** on the Connected devices page.

## Endpoint URL

```http
Local Host   :  POST http://127.0.0.1:5000/oauth/device/revoke
LAN Address  :  POST http://<lan-address>:5000/oauth/device/revoke
Custom Domain:  POST https://<your-custom-domain>/oauth/device/revoke
```

Use the `revocation_endpoint` from [Discovery](discovery.md).

## Request Parameters

Form-encoded (`application/x-www-form-urlencoded`).

| Parameter | Required | Description |
| --- | --- | --- |
| `token` | Yes | The device's current refresh token |
| `token_type_hint` | No | `refresh_token` |
| `client_id` | Yes | The client the device signed in as. With another `client_id`, nothing is signed out |

## Sample cURL Request

```bash
curl -X POST https://<your-custom-domain>/oauth/device/revoke \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-urlencode 'token=<refresh_token>' \
  --data-urlencode 'token_type_hint=refresh_token' \
  --data-urlencode 'client_id=openalgo-mobile'
```

## Sample API Response

```json
{}
```

## Notes

* **Always 200** for a form-encoded request, whether or not the token was known, so the answer reveals nothing about it. A body that is not form-encoded is a 400 `invalid_request`.
* **Works while device sign-in is turned off**, because it only takes access away. While the server is not ready it answers 404 `server_not_ready`.
* An access token is not accepted here: revoke with the refresh token, then discard both.
* The trader sees the device under **Signed out in the last 30 days** on **Connected devices**.
* Limited to 20 requests a minute per client address.

**Back to**: [Device Sign-in API](README.md)
