---

## Title

**jsonrpclib 0.2.1 SimpleJSONRPCServer leaks local filesystem paths via verbose JSON-RPC error messages**

---

## Product / Version

* **Package:** `jsonrpclib`
* **Version:** `0.2.1`
* **Component:** `SimpleJSONRPCServer` (`SimpleJSONRPCServer.py`)

---

## Summary

`jsonrpclib` `SimpleJSONRPCServer` component returns verbose error messages to remote clients when a server-side exception occurs. By sending crafted JSON-RPC requests (e.g., invalid argument count), an unauthenticated attacker can trigger exceptions and receive responses containing internal filesystem paths and code locations (file path + line number + exception details).

This results in **information disclosure** that can aid reconnaissance and targeted exploitation.

---

## Impact

An unauthenticated remote attacker can obtain:

* local filesystem paths (e.g., `/Users/<name>/.../site-packages/jsonrpclib/SimpleJSONRPCServer.py`)
* source code locations (line numbers, function names)
* exception types and messages

While this does not directly provide code execution, it enables **fingerprinting and reconnaissance** of the server environment and deployment layout.

**Category:** Information Disclosure / Verbose Error Leakage
**CWE:** CWE-209 (Information Exposure Through an Error Message)

---

## Root Cause

In `SimpleJSONRPCServer.py`, exceptions are caught and a portion of `traceback.format_exc()` is included in the JSON-RPC error message returned to the client (`Fault(-32603, ...)`). This leaks internal paths and stack details externally.

---

## Steps to Reproduce (PoC)

### 1) Start server

**server.py**

```python
from jsonrpclib.SimpleJSONRPCServer import SimpleJSONRPCServer

def add(a, b):
    try:
        print(f"add({a}, {b}) chaqirildi")
        return a + b
    except:
        return "Xatolik yuz berdi"

server = SimpleJSONRPCServer(("127.0.0.1", 8080))
server.register_function(add, "add")
print("JSON-RPC server ishga tushdi: http://127.0.0.1:8080")
server.serve_forever()
```

Run:

```bash
python server.py
```

### 2) Send malformed JSON-RPC request (missing required args)

```http
POST / HTTP/1.1
Host: 127.0.0.1:8080
Content-Type: application/json

{
  "method": "add",
  "params": [],
  "id": 1
}
```

### 3) Observe response leaks internal path

Example response:

```json
{
  "id": 1,
  "jsonrpc": "2.0",
  "error": {
    "code": -32603,
    "message": "Server error:   File \"/Users/asliddin/Desktop/cve/venv/lib/python3.13/site-packages/jsonrpclib/SimpleJSONRPCServer.py\", line 138, in _dispatch | TypeError: add() missing 2 required positional arguments: 'a' and 'b'"
  }
}
```

---

## Expected Behavior

Server should return a generic JSON-RPC internal error such as:

* `code: -32603`
* `message: "Internal error"` (or similar)

…without leaking file paths, stack trace details, or code locations.

---

## Mitigation / Fix Recommendation

* Do **not** include traceback details in responses.
* Log full traceback server-side only.
* Return a generic error message to clients (e.g., `Internal error`).

Example fix approach:

* Replace usage of `traceback.format_exc()` in client responses with a constant message.
* Optionally add a “debug mode” flag (default off) if verbose errors are needed for local development.

---

## Notes (your observation about params)

You noted: “params bo‘sh bo‘lsa ishlaydi faqat”.

To clarify:

* `params: []` for `add(a,b)` is invalid (missing arguments) and triggers the exception leak.
* When valid parameters are provided, the function works normally:

```json
{"jsonrpc":"2.0","method":"add","params":[7,10],"id":1}
```

---

## Suggested Severity

**Low (sometimes Medium)** depending on the deployment sensitivity:

* Low: only paths + generic exception text
* Medium: if error messages can reveal secrets/configuration in some cases (not shown here)

---
