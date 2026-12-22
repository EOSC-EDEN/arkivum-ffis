# Run your first identification with curl

This tutorial submits a FFIS request for a single file and retrieves the resulting JSON report.

## Prerequisites

- An authorised account and an API access token. See [request access](https://github.com/EOSC-EDEN/wp2-arkivum-eden-wrapper#request-access).
- A small test file, such as a CSV file, which you have uploaded to your assigned FFIS service. Use the relative ingest path returned by the upload process.
- A terminal with `curl` and `jq`.

## 1. Set the request details

Set the base URL supplied for your Wrapper API (including any API prefix, but no trailing slash). Set the relative path to your uploaded file.

```bash
export API_BASE_URL="https://your-wrapper-api.example"
export INGEST_PATH="example.csv"
read -rs ACCESS_TOKEN
export ACCESS_TOKEN
```

Paste your actual bearer token at the prompt and press Enter. Do not include the word `Bearer` in the token.

## 2. Submit the request for file format identification to the FFIS

```bash
RESPONSE=$(curl -fsS \
  -X POST "$API_BASE_URL/wrapper-requests" \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -d "$(jq -n --arg path "$INGEST_PATH" '{
    service: "file-format-identification",
    source: {ingestPath: $path},
    options: {
      unpack: false,
      extractContent: false,
      isArchive: false
    },
    output: {format: "JSON"}
  }')")

printf '%s\n' "$RESPONSE" | jq
export OPERATION_ID=$(printf '%s\n' "$RESPONSE" | jq -er '.operationId')
```

The API accepts the request with HTTP 202 and returns an operation identifier. Its initial status may be `WAITING_ON_ARKIVUM`.

## 3. Check progress

```bash
curl -fsS "$API_BASE_URL/wrapper-requests/$OPERATION_ID" \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H "Accept: application/json" | jq
```

Repeat after a short delay until `status` is `COMPLETED` and `resultAvailable` is `true`. If the status becomes `FAILED` or `CANCELLED`, inspect the returned status instead of continuing.

## 4. Retrieve the report

```bash
curl -fsS "$API_BASE_URL/wrapper-requests/$OPERATION_ID/results" \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H "Accept: application/json" > ffis-result.json

jq '.results[] | {fileName, identifiers, provenance}' ffis-result.json
```

The report contains a result for the uploaded file. The standalone result lists format candidates and available provenance directly on each file result. For fields and examples, see the [result format](../reference/result-container.md).

Clear the token from your shell when finished:

```bash
unset ACCESS_TOKEN
```
