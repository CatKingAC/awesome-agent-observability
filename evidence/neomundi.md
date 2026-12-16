# NeoMundi Python SDK (neomundi-io/neomundi-python-sdk)

Checked 2026-12-16 with `neomundi==2.3.0` from PyPI (repository last commit 2026-12-13, created 2026-10-17). The SDK is Apache-2.0; the Runtime Measurement API it talks to is a hosted, commercial, metered service.

Claim in the list line: verifies the payload hash and signature of an issued LLM measurement record through the hosted NeoMundi backend.

Run on a Linux box in a fresh venv, with no NeoMundi key and no model or provider key. A placeholder key satisfies the client's format check and is stripped from requests, so only the public verification endpoint was used:

```python
import httpx
from neomundi import NeoMundiClient

def rm(req):
    req.headers.pop("X-API-Key", None)

base = "https://api.neomundi.io"
with httpx.Client(base_url=base, timeout=20, event_hooks={"request": [rm]}) as http:
    c = NeoMundiClient(api_key="ct_test_placeholder", base_url=base, http_client=http)
    r = c.verify("ea135670-bb2a-46fb-b51c-61aebf2c9cb4")   # public FinQA example record
    print(r.http_status, r.valid, r.payload_hash_match, r.signature_valid)
    r = c.verify("00000000-0000-0000-0000-000000000000")   # unknown record
    print(r.http_status, r.valid, r.payload_hash_match, r.signature_valid)
    with c.trace(client_trace_id="t1", model_name="mock", submit=False) as t:
        t.record(prompt="q", response="a", token_count=3)
    print(t.record_.to_dict()["outcome"])
```

```
200 True True True
404 None None None
not_submitted_local_only
```

Not exercised: `client.trace()` with submission, `client.govern()` and `client.stream()`, which need a NeoMundi API key and send measurements to the hosted service.
