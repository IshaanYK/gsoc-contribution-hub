# GSoC Contribution Dossier: `deepset-ai/haystack` #14477

- **Organization**: AI / NLP Open Source
- **Upstream Issue**: [filters: ordering comparisons silently parse non-ISO strings such as "March" and "123" as dates instead of raising FilterError, because _parse_date falls back to the free-form dateutil parser](https://github.com/deepset-ai/haystack/issues/14477)
- **Prepared Branch**: [`IshaanYK:gsoc/fix-14477-filters-ordering-comparisons-silentl`](https://github.com/IshaanYK/haystack/tree/gsoc/fix-14477-filters-ordering-comparisons-silentl)
- **Status**: Ready for Review (Tests Passed)
- **1-Click Open Upstream PR**: [Create Pull Request on GitHub](https://github.com/deepset-ai/haystack/compare/main...IshaanYK:gsoc/fix-14477-filters-ordering-comparisons-silentl?expand=1)

## Root Cause Analysis
`_parse_date` in `haystack/utils/filters.py` attempted `datetime.fromisoformat` and fell back directly to `dateutil.parser.parse(value, default=datetime(1, 1, 1))` without validating an ISO-like prefix. As a result, non-ISO strings such as month names or bare numbers were parsed as dates instead of raising `FilterError`.

## Modified Files
- `haystack/utils/filters.py`
- `test/utils/test_filters.py`

## Local `pytest` Verification
```text
filter_raises_error[Missing condition field key] PASSED [ 90%]
test/utils/test_filters.py::test_document_matches_filter_raises_error[Missing condition operator key] PASSED [ 90%]
test/utils/test_filters.py::test_document_matches_filter_raises_error[Missing condition value key] PASSED [ 91%]
test/utils/test_filters.py::test_document_matches_filter_raises_error[Unknown comparison operator] PASSED [ 91%]
test/utils/test_filters.py::test_document_matches_filter_raises_error[Unknown logical operator] PASSED [ 92%]
test/utils/test_filters.py::test_document_matches_filter_raises_error[Unknown nested logical operator] PASSED [ 92%]
test/utils/test_filters.py::test_document_matches_filter_raises_error[Lowercase logical operator] PASSED [ 93%]
test/utils/test_filters.py::test_document_matches_filter_unknown_operator_error_message[Unknown comparison operator] PASSED [ 93%]
test/utils/test_filters.py::test_document_matches_filter_unknown_operator_error_message[Unknown logical operator] PASSED [ 94%]
test/utils/test_filters.py::test_document_matches_filter_unknown_operator_error_message[Unknown nested logical operator] PASSED [ 94%]
test/utils/test_filters.py::test_document_matches_filter_unknown_operator_error_message[Lowercase logical operator] PASSED [ 95%]
test/utils/test_filters.py::test_document_matches_filter_raises_filter_error_for_datetime_and_numeric_value[2025->] PASSED [ 95%]
test/utils/test_filters.py::test_document_matches_filter_raises_filter_error_for_datetime_and_numeric_value[2025->=] PASSED [ 96%]
test/utils/test_filters.py::test_document_matches_filter_raises_filter_error_for_datetime_and_numeric_value[2025-<] PASSED [ 96%]
test/utils/test_filters.py::test_document_matches_filter_raises_filter_error_for_datetime_and_numeric_value[2025-<=] PASSED [ 97%]
test/utils/test_filters.py::test_document_matches_filter_raises_filter_error_for_datetime_and_numeric_value[2025.0->] PASSED [ 97%]
test/utils/test_filters.py::test_document_matches_filter_raises_filter_error_for_datetime_and_numeric_value[2025.0->=] PASSED [ 98%]
test/utils/test_filters.py::test_document_matches_filter_raises_filter_error_for_datetime_and_numeric_value[2025.0-<] PASSED [ 98%]
test/utils/test_filters.py::test_document_matches_filter_raises_filter_error_for_datetime_and_numeric_value[2025.0-<=] PASSED [ 99%]
test/utils/test_filters.py::test_dotted_field_with_unknown_root_is_treated_as_missing PASSED [100%]

============================= 192 passed in 0.67s =============================
```

## Proposed PR Title & Body
**Title:** `Reject non-ISO strings in ordering filter date parsing`

```markdown
Fixes #14477.

`_parse_date` previously fell back to `dateutil.parser.parse` without checking whether the string had an ISO-like shape, allowing values like month names or bare numbers to be parsed as dates during ordering comparisons. Gated the fallback to ISO-shaped strings (including partial ISO dates like `YYYY` and `YYYY-MM`) while raising `FilterError` for non-ISO strings, and added unit tests in `test/utils/test_filters.py`.
```

## Full Diff
```diff
diff --git a/haystack/utils/filters.py b/haystack/utils/filters.py
index 166b2facc..002ef09dd 100644
--- a/haystack/utils/filters.py
+++ b/haystack/utils/filters.py
@@ -178,24 +178,37 @@ def _greater_than(value: Any, filter_value: Any, strict_datetime_comparison: boo
     return value > filter_value
 
 
+def _looks_like_partial_or_iso_date(value: Any) -> bool:
+    """Check whether a string starts with an ISO date or partial ISO date (`YYYY` or `YYYY-MM`)."""
+    if not isinstance(value, str):
+        return False
+    if len(value) == 4 and value.isdigit():
+        return True
+    if len(value) >= 7 and value[:4].isdigit() and value[4] == "-" and value[5:7].isdigit():
+        return len(value) == 7 or value[7] == "-"
+    return _looks_like_iso_date(value)
+
+
 def _parse_date(value: str) -> datetime:
     """
-    Try parsing the value as an ISO format date, then fall back to dateutil.parser.
+    Try parsing the value as an ISO format date, then fall back to dateutil.parser for ISO-shaped strings.
 
     Partial dates (e.g. "2024" or "2024-06") are completed to the start of the period, so "2024" becomes
     2024-01-01.
     """
+    msg = (
+        "Can't compare strings using operators '>', '>=', '<', '<='. "
+        "Strings are only comparable if they are ISO formatted dates."
+    )
     try:
         return datetime.fromisoformat(value)
-    except (ValueError, TypeError):
+    except (ValueError, TypeError) as exc:
+        if not _looks_like_partial_or_iso_date(value):
+            raise FilterError(msg) from exc
         try:
             return dateutil.parser.parse(value, default=datetime(1, 1, 1))
-        except (ValueError, TypeError) as exc:
-            msg = (
-                "Can't compare strings using operators '>', '>=', '<', '<='. "
-                "Strings are only comparable if they are ISO formatted dates."
-            )
-            raise FilterError(msg) from exc
+        except (ValueError, TypeError) as parse_exc:
+            raise FilterError(msg) from parse_exc
 
 
 def _ensure_both_dates_naive_or_aware(date1: datetime, date2: datetime) -> tuple[datetime, datetime]:
diff --git a/test/utils/test_filters.py b/test/utils/test_filters.py
index 7f615ceb9..66fd734a0 100644
--- a/test/utils/test_filters.py
+++ b/test/utils/test_filters.py
@@ -654,6 +654,22 @@ def test_document_matches_filter(filters, document, expected_result):
     assert document_matches_filter(filters, document) == expected_result
 
 
+@pytest.mark.parametrize(
+    "operator,document_value,filter_value",
+    [
+        (">", "March", "February"),
+        (">", "123", "45"),
+        (">=", "May 5", "May 4"),
+    ],
+)
+def test_document_matches_filter_ordering_rejects_non_iso_strings(operator, document_value, filter_value):
+    document = Document(meta={"name": document_value})
+    filters = {"field": "meta.name", "operator": operator, "value": filter_value}
+
+    with pytest.raises(FilterError):
+        document_matches_filter(filters, document)
+
+
 @pytest.mark.parametrize(
     "operator,document_value,filter_value,expected_result",
     [

```
