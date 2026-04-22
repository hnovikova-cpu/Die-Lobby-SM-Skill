# Canva Connect API Reference

## Authentication

Canva uses OAuth 2.0 with PKCE. Token is stored as `CANVA_ACCESS_TOKEN`.

### Check token
```bash
# Test if token is valid
curl -s -o /dev/null -w "%{http_code}" \
  -H "Authorization: Bearer $CANVA_ACCESS_TOKEN" \
  https://api.canva.com/rest/v1/users/me
# 200 = valid, 401 = expired/missing
```

### OAuth flow (run if token missing or 401)
```
1. Register app at https://www.canva.com/developers/
2. Set redirect URI to http://localhost:3000/callback
3. Open auth URL in browser:
   https://www.canva.com/api/oauth/authorize
     ?client_id=YOUR_CLIENT_ID
     &response_type=code
     &redirect_uri=http://localhost:3000/callback
     &scope=design:content:read design:content:write asset:read asset:write
     &code_challenge=BASE64URL(SHA256(code_verifier))
     &code_challenge_method=S256
4. Exchange code for token:
   POST https://api.canva.com/rest/v1/oauth/token
     grant_type=authorization_code
     &code=AUTH_CODE
     &client_id=YOUR_CLIENT_ID
     &redirect_uri=http://localhost:3000/callback
     &code_verifier=CODE_VERIFIER
```

Ask user: "Please add your Canva API credentials to the environment:
- `CANVA_CLIENT_ID` — from https://www.canva.com/developers/
- `CANVA_ACCESS_TOKEN` — run the OAuth flow above"

---

## Core API Calls

### Create a design
```bash
curl -X POST https://api.canva.com/rest/v1/designs \
  -H "Authorization: Bearer $CANVA_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "design_type": {
      "type": "preset",
      "name": "InstagramPost"
    },
    "title": "My Post Title"
  }'
# Returns: { "design": { "id": "DAF...", "urls": { "edit_url": "..." } } }
```

### Create from blank with custom dimensions
```bash
curl -X POST https://api.canva.com/rest/v1/designs \
  -H "Authorization: Bearer $CANVA_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "design_type": {
      "type": "custom",
      "width": 1080,
      "height": 1080,
      "unit": "px"
    },
    "title": "Custom Design"
  }'
```

### Canva preset type names
| Platform/Format | Preset name |
|---|---|
| Instagram Post (square) | `InstagramPost` |
| Instagram Story | `InstagramStory` |
| Facebook Post | `FacebookPost` |
| LinkedIn Banner | `LinkedInBanner` |
| Twitter Post | `TwitterPost` |
| Pinterest Pin | `PinterestPin` |
| Presentation (16:9) | `Presentation` |

### Get design details
```bash
curl https://api.canva.com/rest/v1/designs/{DESIGN_ID} \
  -H "Authorization: Bearer $CANVA_ACCESS_TOKEN"
```

### Export design
```bash
curl -X POST https://api.canva.com/rest/v1/designs/{DESIGN_ID}/export \
  -H "Authorization: Bearer $CANVA_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "format": "png",
    "export_quality": "regular"
  }'
# Returns job ID — poll until complete:
curl https://api.canva.com/rest/v1/exports/{JOB_ID} \
  -H "Authorization: Bearer $CANVA_ACCESS_TOKEN"
```

### Upload a brand asset
```bash
curl -X POST https://api.canva.com/rest/v1/assets \
  -H "Authorization: Bearer $CANVA_ACCESS_TOKEN" \
  -H "Asset-Upload-Metadata: $(echo -n '{"name_base64":"'$(echo -n "logo.png" | base64)'"}' | base64)" \
  -H "Content-Type: image/png" \
  --data-binary @/path/to/logo.png
# Returns: { "asset": { "id": "BAF...", ... } }
```

### List assets (brand kit)
```bash
curl "https://api.canva.com/rest/v1/assets?ownership=owned&type=image" \
  -H "Authorization: Bearer $CANVA_ACCESS_TOKEN"
```

---

## Error Handling

| HTTP Code | Meaning | Action |
|---|---|---|
| 401 | Token expired | Re-run OAuth flow |
| 403 | Insufficient scope | Add required scope to OAuth request |
| 429 | Rate limited | Wait and retry (check `Retry-After` header) |
| 404 | Design not found | Verify design ID in `canva-templates.json` |

---

## After Creating a Design

Always log to `canva-templates.json`:
```json
{
  "platform": "instagram",
  "format": "feed-square",
  "design_id": "DAF...",
  "edit_url": "https://www.canva.com/design/DAF.../edit",
  "title": "Post title",
  "created": "2026-04-20",
  "tags": ["product", "launch"]
}
```

Share the `edit_url` with the user so they can open and further customize in Canva.
