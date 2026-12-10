# Port API Copilot Instructions

You interact with Port's REST API using `curl`.

## 1. Authentication & Base URL
This account is hosted in Port's **US region**. Use the US API base URL:
```bash
PORT_BASE_URL="https://api.us.port.io"
```

### Loading credentials from Zsh
The Port credentials are configured in `~/.zshrc`; do not assume they are available in the command tool's default shell. Run credential-dependent Port API commands through `zsh -lic '…'` so Zsh loads that configuration. Define the credentials as exported variables in `~/.zshrc`, and never print, log, or save their values. If either variable is unavailable, stop and report that credentials could not be loaded.

### Generate an Access Token
Obtain an access token by sending a POST request to `/v1/auth/access_token` with your organization credentials:

```bash
access_token=$(curl --silent --location --request POST "$PORT_BASE_URL/v1/auth/access_token" \
  --header 'Content-Type: application/json' \
  --data-raw "{
    \"clientId\": \"$PORT_CLIENT_ID\",
    \"clientSecret\": \"$PORT_CLIENT_SECRET\"
  }" | jq -r '.accessToken')
```

### Using the Access Token
For all subsequent API calls, include the access token in the `Authorization` header:

```bash
curl --location --request GET "$PORT_BASE_URL/v1/blueprints" \
  --header "Authorization: Bearer $access_token"
```

Important token details:
- An API token is valid for **3 hours**, after which a new token must be requested.
- For each set of credentials, there is only one active token at a time; generating a new token before expiration returns the existing active token.

## 2. API Reference & Spec
Always refer to the official API documentation before constructing payloads:
- **Canonical API Reference**: https://docs.port.io/api-reference/port-api/
- **OpenAPI Spec (JSON)**: https://docs.port.io/openapi.json
- **OpenAPI Spec (YAML)**: https://docs.port.io/openapi.yaml
- **General Documentation**: https://docs.port.io/


### Upsert Behavior
Before upserting an entity, check the blueprint for each requested property and confirm its type. If a property is missing or has the wrong type, ask before changing the shared blueprint schema; preserve its existing properties when updating it. For updates that must retain unspecified entity fields, use upsert=true&merge=true. Treat validation_only=true as non-persistent, even if it returns a successful response, and verify the result with a GET of the entity and its requested properties.