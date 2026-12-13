# GSoC Contribution Dossier: `pallets/flask` #6195

- **Organization**: Pallets / Flask (PSF GSoC)
- **Upstream Issue**: [Default `SESSION_COOKIE_SAMESITE` to `"Lax"`](https://github.com/pallets/flask/issues/6195)
- **Prepared Branch**: [`IshaanYK:gsoc/fix-6195-default-session-cookie-samesite-to-l`](https://github.com/IshaanYK/flask/tree/gsoc/fix-6195-default-session-cookie-samesite-to-l)
- **Status**: Ready for Review (Tests Passed)
- **1-Click Open Upstream PR**: [Create Pull Request on GitHub](https://github.com/pallets/flask/compare/main...IshaanYK:gsoc/fix-6195-default-session-cookie-samesite-to-l?expand=1)

## Root Cause Analysis
`Flask.default_config["SESSION_COOKIE_SAMESITE"]` defaulted to `None`, omitting the `SameSite` attribute on session cookies and relying on browser defaults such as Chrome's temporary Lax-Allow-Unsafe window after cookie creation.

## Modified Files
- `src/flask/app.py`
- `tests/test_basic.py`

## Local `pytest` Verification
```text
........................................................................ [ 53%]
...............................................................          [100%]
135 passed in 3.60s
```

## Proposed PR Title & Body
**Title:** `Default SESSION_COOKIE_SAMESITE to "Lax"`

```markdown
Fixes #6195.

Changes the default value of `SESSION_COOKIE_SAMESITE` in `Flask.default_config` from `None` to `"Lax"` so session cookies explicitly send `SameSite=Lax` unless configured otherwise.

Adds a unit test in `tests/test_basic.py` verifying the default config value and `Set-Cookie` header behavior.
```

## Full Diff
```diff
diff --git a/src/flask/app.py b/src/flask/app.py
index 9b8b249e..fc7bc114 100644
--- a/src/flask/app.py
+++ b/src/flask/app.py
@@ -219,7 +219,7 @@ class Flask(App):
         "SESSION_COOKIE_HTTPONLY": True,
         "SESSION_COOKIE_SECURE": False,
         "SESSION_COOKIE_PARTITIONED": False,
-        "SESSION_COOKIE_SAMESITE": None,
+        "SESSION_COOKIE_SAMESITE": "Lax",
         "SESSION_REFRESH_EACH_REQUEST": True,
         "MAX_CONTENT_LENGTH": None,
         "MAX_FORM_MEMORY_SIZE": 500_000,
diff --git a/tests/test_basic.py b/tests/test_basic.py
index c051b44e..600c2887 100644
--- a/tests/test_basic.py
+++ b/tests/test_basic.py
@@ -354,6 +354,18 @@ def test_session_using_session_settings(app, client):
     assert "partitioned" in cookie
 
 
+def test_session_samesite_default(app: flask.Flask, client: FlaskClient) -> None:
+    assert app.config["SESSION_COOKIE_SAMESITE"] == "Lax"
+
+    @app.post("/set")
+    def set_session() -> str:
+        flask.session["k"] = "v"
+        return "ok"
+
+    rv = client.post("/set")
+    assert "samesite=lax" in rv.headers["set-cookie"].lower()
+
+
 def test_session_using_samesite_attribute(app, client):
     @app.route("/")
     def index():

```
