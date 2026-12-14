# ntn-cpa-product-check-app

A MuleSoft (Mule 4) API that checks CPA product and product group details for Salesforce. The product check calls the JD Edwards (JDE) `getPartsDetail` SOAP business service and returns the result as JSON.

| | |
|---|---|
| Version | `1.0.0-rc8` |
| Mule runtime | 4.9.3 (minimum 4.9.0, Enterprise Edition) |
| Java | 17 |
| Build | Maven, `mule-maven-plugin` 4.10.1 |
| Tests | MUnit |

## Endpoints

The HTTP listener runs on `0.0.0.0:8081`. The API is defined in [`ntn-cpa-product-check-app.raml`](src/main/resources/api/ntn-cpa-product-check-app.raml) and routed with APIkit.

### `GET /productCheck`

Calls JDE `getPartsDetail` for a part.

| Query parameter | Description |
|---|---|
| `PartId` | Part number, sent to JDE as `part` |
| `ShipTo` | Ship-to address, sent to JDE as `shipTo` |
| `SFID` | Salesforce ID. Read into a variable but not sent to JDE |

```bash
curl "http://localhost:8081/productCheck?PartId=<part>&ShipTo=<shipTo>&SFID=<salesforceId>"
```

Response shape:

```json
{
  "responseDetailParts": {
    "...": "other fields returned by JDE",
    "partDetails": [
      { "...": "part fields", "branchQuantities": [] }
    ]
  }
}
```

### `GET /productCheck/group`

**Currently a stub.** It does not call JDE, and returns a fixed response that echoes `ShipTo`:

```json
{
  "rebate": {
    "rebateCode1": "",
    "rebateCode2": "",
    "shipTo": "<ShipTo>",
    "flag": "Y"
  },
  "message": "",
  "returnCode": "OK"
}
```

## Project structure

```
src/main/mule/
  api.xml                               HTTP listener and APIkit router
  cpa-product-check-sf-to-jde.xml       Product check flow
  cpa-product-group-check-sf-to-jde.xml Product group check flow (stub)
  global.xml                            Connector and property configuration
  global-error-handler.xml              Default error handler and email alert
src/main/resources/
  api/                                  RAML specification and examples
  properties/                           Per-environment configuration
src/test/resources/munit/               MUnit test suite
```

## Configuration

Two system properties are required at startup:

| Property | Purpose |
|---|---|
| `env` | Selects `properties/${env}-properties.yaml` and `${env}-secure-properties.yaml`: `dev`, `uat` or `prod` |
| `env.key` | Decryption key for the secure properties (Blowfish) |

Get the key from the team. Do not commit it.

`common.yaml` holds shared settings (timeouts, retries, defaults). Each environment file holds the JDE WSDL location, SMTP recipients and Outlook 365 settings. The secure files hold:

- `smtp.user`, `smtp.password`
- `wsdl.password`
- `outlook.client_id`, `outlook.client_secret`

`dev` and `uat` point to the JDE `PY920` service on the `ntnpy` host; `prod` points to the `ntnpd` host.

> **Note:** `env=local` does not currently work. The local property files are missing settings that `global.xml` requires (including `wsdl.service`, `wsdl.userName`, `wsdl.password` and the Outlook settings). Use `dev` for local runs.

## Running locally

Prerequisites:

- JDK 17
- Maven
- Anypoint Studio (or a Mule 4.9 EE runtime)
- Anypoint Platform credentials in your Maven `settings.xml`, to resolve Exchange and MuleSoft Enterprise dependencies
- Network access to the JDE web service

In Anypoint Studio, import the project, then add these to the run configuration's VM arguments:

```
-M-Denv=dev -M-Denv.key=<key>
```

## Build and test

```bash
# Run MUnit tests (also writes an HTML coverage report under target/)
mvn clean test -Denv=dev -Denv.key=<key>

# Build the deployable JAR into target/
mvn clean package -Denv=dev -Denv.key=<key>
```

The `pom.xml` has no deployment configuration, so deploy the packaged JAR through Anypoint Runtime Manager or your CI/CD pipeline.

## Error handling

Errors are emailed through the Outlook 365 connector to the addresses in `smtp.to`.

- [`global-error-handler.xml`](src/main/mule/global-error-handler.xml) is the default handler.
- The product check flow also has its own handler around the JDE call, which sends an alert and then propagates the error. One JDE failure can therefore produce two emails.

## Known issues

- `GET /productCheck` sends `requestQuantity` to JDE from a `Qty` variable that the flow never sets, so no quantity is passed.
- `GET /productCheck/group` returns placeholder data.
- The RAML does not declare the query parameters, and declares `application/xml` as the media type although successful responses are JSON.
- `pom.xml` lists several dependencies twice, some with different versions (secure configuration property module, MUnit runner and tools).
- `uat-properties.yaml` sets `app.name` to `pricing-availability`.
