# DUAL OpenAPI Specification

Complete OpenAPI 3.1.0 specification for the DUAL Platform API v3. Includes 70 paths, 100 operations, and comprehensive schema definitions for code generation and documentation.

## Overview

This repository contains the authoritative OpenAPI specification for the DUAL Platform API:

- **OpenAPI 3.1.0** format
- **70 API Paths** - All endpoints documented
- **100 Operations** - Every method specified
- **14 Tags** - Organized by API module
- **Full Schema Definitions** - Request and response types
- **Code Generation Ready** - Supports OpenAPI tools

## Files

- `openapi.json` - Complete OpenAPI specification
- `api-reference.html` - Interactive HTML documentation

## Quick Start

### View Interactive Documentation

1. Open `api-reference.html` in your web browser
2. Browse endpoints by tag (Payments, Wallets, Objects, etc.)
3. Try requests with the built-in interface
4. View request/response examples

### Validate the Specification

```bash
# Using Spectacle CLI
npm install -g swagger-cli
swagger-cli validate openapi.json

# Using openapi3-validator
npm install -g openapi3-validator
openapi3-validator openapi.json
```

### Generate Client Code

Several tools can generate client libraries from this spec:

#### TypeScript (OpenAPI Generator)

```bash
npx @openapitools/openapi-generator-cli generate \
  -i openapi.json \
  -g typescript-fetch \
  -o ./generated-client
```

#### Python (OpenAPI Generator)

```bash
docker run --rm \
  -v ${PWD}:/local openapitools/openapi-generator-cli \
  generate -i /local/openapi.json \
  -g python \
  -o /local/generated-client
```

#### Go (OpenAPI Generator)

```bash
docker run --rm \
  -v ${PWD}:/local openapitools/openapi-generator-cli \
  generate -i /local/openapi.json \
  -g go \
  -o /local/generated-client
```

#### Java (OpenAPI Generator)

```bash
docker run --rm \
  -v ${PWD}:/local openapitools/openapi-generator-cli \
  generate -i /local/openapi.json \
  -g java \
  -o /local/generated-client
```

#### Ruby (OpenAPI Generator)

```bash
docker run --rm \
  -v ${PWD}:/local openapitools/openapi-generator-cli \
  generate -i /local/openapi.json \
  -g ruby \
  -o /local/generated-client
```

## API Structure

### Base URL

```
https://blockv-labs.io
```

### Authentication

The API uses two authentication schemes:

#### Bearer Token (JWT)

```
Authorization: Bearer eyJhbGc...
```

Obtained via:
```
POST /wallets/login
```

#### API Key

```
X-API-Key: api_key_here
```

Created via:
```
POST /api-keys
Authorization: Bearer <jwt_token>
```

## API Tags (14 Modules)

| Tag | Paths | Operations | Purpose |
|-----|-------|-----------|---------|
| **payments** | 2 | 2 | Payment configuration and deposits |
| **support** | 3 | 4 | Support messages and requests |
| **organizations** | 8 | 17 | Organization and member management |
| **ebus** | 4 | 8 | Event bus actions and execution |
| **wallets** | 8 | 14 | Wallet authentication and management |
| **apikeys** | 2 | 3 | API key management |
| **templates** | 4 | 7 | Template creation and variations |
| **objects** | 5 | 9 | Digital asset management |
| **faces** | 3 | 6 | Face and variant management |
| **storage** | 4 | 5 | File upload and management |
| **notifications** | 4 | 7 | Messages and notifications |
| **webhooks** | 3 | 6 | Webhook management |
| **sequencer** | 4 | 4 | Batch and checkpoint management |
| **indexer** | 7 | 7 | Public API (no auth required) |

**Total: 70 paths, 100+ operations**

## Common Paths

### Payments

```
GET    /payments/config
GET    /payments/deposits
```

### Support

```
POST   /support/request-access
GET    /support
POST   /support
GET    /support/{messageId}
```

### Organizations

```
GET    /organizations
POST   /organizations
GET    /organizations/{organizationId}
PUT    /organizations/{organizationId}
GET    /organizations/{organizationId}/balance
GET    /organizations/{organizationId}/balance/history
GET    /organizations/{organizationId}/members
POST   /organizations/{organizationId}/members
DELETE /organizations/{organizationId}/members/{memberId}
PATCH  /organizations/{organizationId}/members/{memberId}
GET    /organizations/{organizationId}/roles
POST   /organizations/{organizationId}/roles
PATCH  /organizations/{organizationId}/roles/{roleId}
DELETE /organizations/{organizationId}/roles/{roleId}
POST   /organizations/{organizationId}/invitations
GET    /organizations/{organizationId}/invitations
DELETE /organizations/{organizationId}/invitations/{invitationId}
POST   /organizations/invitations/{invitationId}/accept
```

### Event Bus (Actions)

```
POST   /ebus/actions
GET    /ebus/actions
GET    /ebus/actions/{actionId}
POST   /ebus/actions/batch
GET    /ebus/action-types
POST   /ebus/action-types
GET    /ebus/action-types/{actionTypeId}
PUT    /ebus/action-types/{actionTypeId}
```

### Wallets (Authentication)

```
POST   /wallets/login
POST   /wallets/login/guest
POST   /wallets/reset-code
POST   /wallets/reset-code/verify
POST   /wallets/register
POST   /wallets/register/verify
GET    /wallets/me
PATCH  /wallets/me
DELETE /wallets/me
GET    /wallets/me/linked
GET    /wallets/{walletId}
GET    /wallets/{walletId}/linked
POST   /wallets/link
POST   /wallets/token/refresh
```

### API Keys

```
GET    /api-keys
POST   /api-keys
DELETE /api-keys/{apiKeyId}
```

### Templates

```
GET    /templates
POST   /templates
GET    /templates/{templateId}
PATCH  /templates/{templateId}
DELETE /templates/{templateId}
GET    /templates/{templateId}/variations
POST   /templates/{templateId}/variations
```

### Objects

```
GET    /objects
GET    /objects/{objectId}
PATCH  /objects/{objectId}
GET    /objects/{objectId}/children
GET    /objects/{objectId}/parents
GET    /objects/{objectId}/activity
GET    /objects/{objectId}/geo
POST   /objects/search
POST   /objects/count
```

### Faces

```
GET    /faces
POST   /faces
GET    /faces/{faceId}
PATCH  /faces/{faceId}
DELETE /faces/{faceId}
GET    /faces/template/{templateId}
```

### Storage

```
POST   /storage/upload
GET    /storage/{fileId}
DELETE /storage/{fileId}
GET    /storage/template/{templateId}
POST   /storage/template/{templateId}
```

### Notifications

```
GET    /messages
POST   /messages/send
GET    /messages/templates
GET    /messages/templates/{templateId}
POST   /messages/templates
PATCH  /messages/templates/{templateId}
DELETE /messages/templates/{templateId}
```

### Webhooks

```
GET    /webhooks
POST   /webhooks
GET    /webhooks/{webhookId}
PATCH  /webhooks/{webhookId}
DELETE /webhooks/{webhookId}
POST   /webhooks/{webhookId}/test
```

### Sequencer

```
GET    /batches
GET    /batches/{batchId}
GET    /checkpoints
GET    /checkpoints/{checkpointId}
```

### Indexer (Public - No Auth)

```
GET    /public/templates
GET    /public/templates/{templateId}
GET    /public/objects/{objectId}
POST   /public/objects/search
GET    /public/faces/template/{templateId}
GET    /public/organizations/{organizationId}
GET    /public/stats
```

## Using with Tools

### Postman Import

1. Open Postman
2. Click **File** → **Import**
3. Select **Link** tab
4. Paste URL or upload `openapi.json`
5. Click **Import**

### Redoc Viewer

View the API with Redoc UI:

```bash
docker run -p 8080:80 -v ${PWD}:/specs redocly/redoc \
  serve /specs/openapi.json
```

Then visit: `http://localhost:8080`

### Swagger UI

View with Swagger UI:

```bash
docker run -p 8080:80 \
  -v ${PWD}:/spec \
  swaggerapi/swagger-ui \
  -e /spec/openapi.json
```

Then visit: `http://localhost:8080`

## Schema Examples

### Wallet Object

```json
{
  "id": "wallet_123",
  "email": "user@example.com",
  "status": "active",
  "createdAt": "2025-01-01T00:00:00Z",
  "updatedAt": "2025-01-01T00:00:00Z"
}
```

### Object (Digital Asset)

```json
{
  "id": "obj_123",
  "templateId": "template_456",
  "properties": {
    "name": "My Item",
    "status": "active"
  },
  "createdAt": "2025-01-01T00:00:00Z",
  "updatedAt": "2025-01-01T00:00:00Z"
}
```

### Template

```json
{
  "id": "template_123",
  "name": "My Template",
  "description": "Template description",
  "properties": {
    "name": { "type": "string" },
    "status": { "type": "string" }
  },
  "createdAt": "2025-01-01T00:00:00Z"
}
```

## Error Responses

All error responses follow this format:

```json
{
  "code": "ERROR_CODE",
  "status": 400,
  "body": {
    "message": "Error description",
    "details": {}
  }
}
```

Common error codes:

| Code | Status | Description |
|------|--------|-------------|
| `INVALID_CREDENTIALS` | 401 | Login failed |
| `UNAUTHORIZED` | 401 | Missing or invalid token |
| `FORBIDDEN` | 403 | Insufficient permissions |
| `NOT_FOUND` | 404 | Resource not found |
| `VALIDATION_ERROR` | 400 | Invalid parameters |
| `RATE_LIMITED` | 429 | Too many requests |
| `SERVER_ERROR` | 500 | Internal server error |

## Validation

### Validate Against Schema

```bash
# Using swagger-cli
npm install -g swagger-cli
swagger-cli validate openapi.json

# Using openapi3-validator
npm install -g openapi3-validator
openapi3-validator openapi.json

# Using Spectacle
npm install -g spectacle-docs
spectacle openapi.json
```

## Code Generation

### Generate TypeScript Client

```bash
npx @openapitools/openapi-generator-cli generate \
  -i openapi.json \
  -g typescript-fetch \
  -o ./generated \
  -c '{
    "packageName": "@dual/api-client",
    "npmName": "@dual/api-client",
    "npmVersion": "1.0.0"
  }'
```

### Generate Go Client

```bash
docker run --rm \
  -v ${PWD}:/local openapitools/openapi-generator-cli generate \
  -i /local/openapi.json \
  -g go \
  -o /local/generated \
  --package-name dualapi
```

### Generate Python Client

```bash
docker run --rm \
  -v ${PWD}:/local openapitools/openapi-generator-cli generate \
  -i /local/openapi.json \
  -g python \
  -o /local/generated \
  -c '{
    "packageName": "dual_api_client",
    "projectName": "dual-api-client"
  }'
```

## Live Documentation

View the live interactive documentation:
https://dual-docs.vercel.app/docs/developer-kit/api-reference

## Support

- Documentation: https://dual-docs.vercel.app
- GitHub Issues: https://github.com/ro-ro-b/dual-openapi/issues
- Discord: https://discord.gg/dual

## Related Repositories

- [dual-sdk](https://github.com/ro-ro-b/dual-sdk) - TypeScript SDK
- [dual-cli](https://github.com/ro-ro-b/dual-cli) - Command-line interface
- [dual-postman](https://github.com/ro-ro-b/dual-postman) - Postman collection
- [dual-migration-guide](https://github.com/ro-ro-b/dual-migration-guide) - v2 to v3 migration
- [dual-developer-kit](https://github.com/ro-ro-b/dual-developer-kit) - Complete developer kit

## License

MIT - Copyright (c) 2025 DUAL Platform
