# Product Pricing API — MuleSoft Consultant Exercise

## Architecture

```
Client
  └── HTTP Listener (APIkit Router)
        ├── POST   /products              → Create Product Sub-Flow
        ├── GET    /products              → Get All Products + Pagination + Currency Conversion
        ├── PUT    /products/{productId}  → Update Product Sub-Flow
        └── DELETE /products/{productId} → Delete Product Sub-Flow
              ↓
       Currency SAPI (internal proxy)
              ↓
       External Currency Exchange API
              ↓
       Salesforce Product2 Object
```

---

## Project Structure

```
product-pricing-api/
├── pom.xml
├── doc/README.md
└── src/
    ├── main/mule/
    │   ├── global-config.xml         # HTTP, Salesforce, SecureProperties configs
    │   ├── product-pricing-api.xml   # APIkit router + flow entry points
    │   ├── product-sub-flows.xml     # CRUD business logic + currency sub-flows
    │   ├── currency-sapi.xml         # Internal Currency SAPI/proxy
    │   └── error-handling.xml        # Global error handler
    ├── main/resources/
    │   ├── api/product-pricing-api.raml
    │   ├── properties/dev.yaml
    │   ├── properties/prod.yaml
    │   └── log4j2.xml
    └── test/mule/
        └── product-pricing-api-test.xml  # 7 MUnit test cases
```

---

## Salesforce Setup — Custom Fields on Product2

| API Name         | SF Type            | Notes                               |
|------------------|--------------------|-------------------------------------|
| `ExternalId__c`  | Text(12), Ext ID   | Maps to productId. Mark as Unique + External ID |
| `CurrencyCode__c`| Text(3), Required  | ISO 4217 code (e.g. USD). Default: USD |
| `ProductPrice__c`| Number(16,2), Req. | Product price, up to 2 decimal places |

Standard fields used: `Name` (productName), `ProductCode` (productCode), `Description`, `IsActive` (filter).

---

## API Endpoints

### POST /api/v1/products — Create Product

**Request Body:**
```json
{
  "productId": "P00000000001",
  "productName": "Premium Widget",
  "productCode": "WDGT001",
  "description": "A high quality widget",
  "currencyCode": "USD",
  "productPrice": 99.99
}
```

**Response 201:**
```json
{
  "salesforceId": "a01Qy000001xxxxx",
  "productId": "P00000000001",
  "productName": "Premium Widget",
  "productCode": "WDGT001",
  "currencyCode": "USD",
  "productPrice": 99.99,
  "originalCurrencyCode": "USD",
  "originalPrice": 99.99
}
```

---

### GET /api/v1/products — Get All Products

**Query Parameters:**

| Param | Type | Default | Notes |
|---|---|---|---|
| `limit` | integer (1-100) | 10 | Page size |
| `offset` | integer (>=0) | 0 | Start index |
| `currencyCode` | string (3 chars) | USD | Target display currency |

**Example:** `GET /api/v1/products?limit=5&offset=0&currencyCode=INR`

**Response 200:**
```json
{
  "totalRecords": 42,
  "pageSize": 5,
  "pageOffset": 0,
  "currencyCode": "INR",
  "products": [
    {
      "productId": "P00000000001",
      "productName": "Premium Widget",
      "currencyCode": "INR",
      "productPrice": 8312.17,
      "originalCurrencyCode": "USD",
      "originalPrice": 99.99
    }
  ]
}
```

---

### PUT /api/v1/products/{productId} — Update Product

Updatable fields: `productName`, `description`, `currencyCode`, `productPrice`.

`productCode` is **immutable** — a 400 is returned if included in the request body.

---

### DELETE /api/v1/products/{productId} — Delete Product

**Response 200:**
```json
{
  "message": "Product deleted successfully",
  "productId": "P00000000001",
  "deletedAt": "2024-01-15T10:30:00Z"
}
```

---

## Field Validations

| Field | Rule |
|---|---|
| `productId` | Exactly 12 chars, pattern `P[0-9]{11}` (e.g. P00000000001) |
| `productCode` | 3–20 uppercase alphanumeric (e.g. XYZ12345). Immutable on update. |
| `currencyCode` | Exactly 3 uppercase letters (ISO 4217, e.g. USD, INR, EUR) |
| `productPrice` | Non-negative number, up to 2 decimal places |
| `productName` | Not blank |

---

## Security

- **Client ID Enforcement** applied via Anypoint Platform API policy
- **SLA Rate Limiting**: 100 requests/minute per client ID
- **Secure Properties**: Salesforce credentials encrypted with AES-256-CBC. Key passed as runtime property `enc.key`

---

## Error Handling

| HTTP | Error Code | Scenario |
|---|---|---|
| 400 | BAD_REQUEST | Validation failed, productCode update attempted |
| 404 | NOT_FOUND | Product not found by productId |
| 405 | METHOD_NOT_ALLOWED | HTTP verb not supported |
| 409 | CONFLICT | Duplicate productId or productCode |
| 415 | UNSUPPORTED_MEDIA_TYPE | Non-JSON content-type |
| 503 | SERVICE_UNAVAILABLE | Currency Conversion API unreachable |
| 500 | INTERNAL_SERVER_ERROR | Unexpected Mule or Salesforce error |

All errors return: `errorCode`, `message`, `timestamp`, `correlationId`.

---

## Logging Strategy

All log entries follow the pattern: `[ACTION] correlationId=xxx key=value ...`

- **INFO**: Requests received, successful CRUD operations
- **WARN**: Client errors (400, 404)
- **ERROR**: Server errors (500, 503)
- **DEBUG**: Sub-flow tracing (dev only)

---

## Deployment — CloudHub

### Via Maven Plugin

```bash
mvn clean deploy -DmuleDeploy \
  -Danypoint.username=YOUR_USERNAME \
  -Danypoint.password=YOUR_PASSWORD \
  -Denc.key=YOUR_ENCRYPTION_KEY \
  -Dmule.env=prod
```

### Runtime Properties Required

| Property | Description |
|---|---|
| `mule.env` | dev or prod |
| `enc.key` | AES decryption key for secure properties |
| `salesforce.username` | Salesforce login |
| `salesforce.password` | Encrypted Salesforce password |
| `salesforce.securityToken` | Encrypted Salesforce security token |

---

## MUnit Test Cases (7 total)

| ID | Test | Type |
|---|---|---|
| TC001 | Create product happy path | Success |
| TC002 | Invalid productId format rejected | Validation |
| TC003 | Negative price rejected | Validation |
| TC004 | Update non-existent product → 404 | Error handling |
| TC005 | Delete non-existent product → 404 | Error handling |
| TC006 | Delete product successfully | Success |
| TC007 | Update with productCode field → 400 | Business rule |

---

## Key Design Decisions

1. **ExternalId__c** used as the business key to keep the API decoupled from Salesforce internal record IDs.
2. **Currency SAPI** wraps the external API adding governance, logging, and response normalisation — following MuleSoft's 3-layer architecture.
3. **Batch conversion** in Get All uses a `foreach` loop, supporting products with mixed base currencies.
4. **Pagination** uses SOQL `LIMIT`/`OFFSET` with a separate COUNT query for accurate `totalRecords`.
5. **productCode immutability** enforced at the Mule layer with an explicit `choice` + `raise-error` before touching Salesforce.
6. **Global Error Handler** centralises all error mapping, keeping business flows clean.
