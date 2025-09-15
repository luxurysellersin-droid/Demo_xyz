# API: <Endpoint or Method>

## Summary

What this endpoint/method does.

## Request

- Method: GET|POST|PUT|DELETE
- URL: `/path/{param}`
- Headers: `Header-Name: value`
- Query Params:
	- `key` — description
- Body (JSON):
```json
{
	"field": "value"
}
```

## Response

- Status: 200
- Headers: `Content-Type: application/json`
- Body:
```json
{
	"data": {}
}
```

## Errors

- 400 — reason
- 404 — reason
- 500 — reason

## Examples

```bash
curl -s -X GET "https://api.example.com/path" -H "Authorization: Bearer $TOKEN"
```

```ts
const res = await client.method(/* args */)
```

## Notes

- Pagination, rate limits, idempotency, auth scopes, etc.
