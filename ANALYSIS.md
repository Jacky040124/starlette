# Issue Analysis: fix: CORSMiddleware now checks Authorization header for credentialed requests

When using wildcard origins (allow_origins=['*']), the middleware now
correctly identifies requests with Authorization headers as credentialed
and returns the explicit origin instead of '*'.

This prevents CORS violations when using token-based authentication
(Bearer tokens, JWT, etc.) with wildcard origins.

Fixes #1832

## Summary

CORSMiddleware does not check for Authorization header when determining if a request is credentialed, causing CORS violations when using wildcard origins with token-based authentication

## Root Cause Analysis

The CORS specification states that when credentials are included in a request, the Access-Control-Allow-Origin response header cannot be set to '*' - it must be the specific origin. The CORSMiddleware currently only checks for the presence of cookies to determine if a request is credentialed (line 164 in cors.py: `has_cookie = "cookie" in request_headers`), but it does not check for the Authorization header. This is problematic because:

1. According to the Fetch Standard, credentials include cookies, HTTP authentication (Authorization header), and TLS client certificates
2. Token-based authentication using Bearer tokens in the Authorization header is widely used in modern APIs
3. When a request includes an Authorization header and allow_origins=['*'], the middleware returns 'Access-Control-Allow-Origin: *', which browsers reject as a CORS violation
4. The middleware correctly handles this for cookies (lines 168-169), but the same logic should apply to Authorization headers

The issue occurs in the `send` method of CORSMiddleware where it determines whether to use an explicit origin or wildcard. The condition should check for both cookies AND Authorization headers to properly identify credentialed requests.

## Affected Files

- `starlette/middleware/cors.py`
- `tests/middleware/test_cors.py`

## Key Code Insights

### `starlette/middleware/cors.py`
**Lines:** 161-174

This is the core of the issue. The middleware only checks for cookies (line 164: `has_cookie = "cookie" in request_headers`) when determining if a request is credentialed. It should also check for the Authorization header. When a credentialed request is sent with allow_origins=['*'], the response must use the explicit origin instead of '*' to comply with CORS specification.

```
async def send(self, message: Message, send: Send, request_headers: Headers) -> None:
    if message["type"] != "http.response.start":
        await send(message)
        return

    message.setdefault("headers", [])
    headers = MutableHeaders(scope=message)
    headers.update(self.simple_headers)
    origin = request_headers["Origin"]
    has_cookie = "cookie" in request_headers

    # If request includes any cookie headers, then we must respond
    # with the specific origin instead of '*'.
    if self.allow_all_origins and has_cookie:
        self.allow_explicit_origin(headers, origin)
```

### `tests/middleware/test_cors.py`
**Lines:** 407-428

This test validates that when cookies are present with wildcard origins, the specific origin is returned. However, there's no equivalent test for Authorization headers. A similar test should be added to verify that requests with Authorization headers also receive the explicit origin instead of '*'.

```
def test_cors_credentialed_requests_return_specific_origin(
    test_client_factory: TestClientFactory,
) -> None:
    def homepage(request: Request) -> PlainTextResponse:
        return PlainTextResponse("Homepage", status_code=200)

    app = Starlette(
        routes=[Route("/", endpoint=homepage)],
        middleware=[Middleware(CORSMiddleware, allow_origins=["*"])],
    )
    client = test_client_factory(app)

    # Test credentialed request
    headers = {"Origin": "https://example.org", "Cookie": "star_cookie=sugar"}
    response = client.get("/", headers=headers)
    assert response.status_code == 200
    assert response.text == "Homepage"
    assert response.headers["access-control-allow-origin"] == "https://example.org"
    assert "access-control-allow-credentials" not in response.headers
```

### `tests/middleware/test_cors.py`
**Lines:** 51-60

This test in test_cors_allow_all shows that when allow_credentials=True and a cookie is present, the middleware correctly returns the specific origin. The same behavior should occur when an Authorization header is present, regardless of the allow_credentials setting, because the Authorization header itself makes the request credentialed.

```
# Test standard credentialed response
headers = {"Origin": "https://example.org", "Cookie": "star_cookie=sugar"}
response = client.get("/", headers=headers)
assert response.status_code == 200
assert response.text == "Homepage"
assert response.headers["access-control-allow-origin"] == "https://example.org"
assert response.headers["access-control-expose-headers"] == "X-Status"
assert response.headers["access-control-allow-credentials"] == "true"
```


## Suggested Fix

The fix should modify the `send` method in CORSMiddleware to check for both cookies and Authorization headers when determining if a request is credentialed:

1. Change line 164 from:
   `has_cookie = "cookie" in request_headers`
   to:
   `has_credentials = "cookie" in request_headers or "authorization" in request_headers`

2. Update line 168 from:
   `if self.allow_all_origins and has_cookie:`
   to:
   `if self.allow_all_origins and has_credentials:`

3. Update the comment on lines 166-167 to reflect that both cookies and Authorization headers are checked

4. Add test cases to verify that:
   - Requests with Authorization header and wildcard origins return the specific origin
   - Requests with both Authorization and Cookie headers behave correctly
   - Requests with Authorization header but no wildcard origins continue to work as expected

This change ensures that token-based authentication (Bearer tokens, JWT, etc.) sent via the Authorization header will work correctly with CORS when using wildcard origins, preventing browser CORS violations.

---

## References

- Issue: #N/A
- Generated by OpenQuest Agent
