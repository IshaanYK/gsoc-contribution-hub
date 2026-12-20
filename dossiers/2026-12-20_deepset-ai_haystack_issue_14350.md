# GSoC Contribution Dossier: `deepset-ai/haystack` #14350

- **Organization**: AI / NLP Open Source
- **Upstream Issue**: [filters: an ordering comparison against a list or dict valued field leaks a raw TypeError instead of raising FilterError, because _prepare_ordering_comparison only rejects a list filter value](https://github.com/deepset-ai/haystack/issues/14350)
- **Prepared Branch**: [`IshaanYK:gsoc/fix-14350-filters-an-ordering-comparison-again`](https://github.com/IshaanYK/haystack/tree/gsoc/fix-14350-filters-an-ordering-comparison-again)
- **Status**: Ready for Review (Tests Passed)
- **1-Click Open Upstream PR**: [Create Pull Request on GitHub](https://github.com/deepset-ai/haystack/compare/main...IshaanYK:gsoc/fix-14350-filters-an-ordering-comparison-again?expand=1)

## Root Cause Analysis
`_prepare_ordering_comparison` in `haystack/utils/filters.py` checks `isinstance(filter_value, list)` and datetime mismatches, but does not reject `list` or `dict` document `value`s. Ordering comparisons then evaluate `value > filter_value` directly and raise an uncaught `TypeError`.

## Modified Files
- `haystack/utils/filters.py`
- `test/utils/test_filters.py`

## Local `pytest` Verification
```text
raises_error[doc_value0-<] PASSED [ 90%]
test/utils/test_filters.py::test_document_matches_filter_ordering_with_list_or_dict_document_value_raises_error[doc_value0-<=] PASSED [ 91%]
test/utils/test_filters.py::test_document_matches_filter_ordering_with_list_or_dict_document_value_raises_error[doc_value1->] PASSED [ 91%]
test/utils/test_filters.py::test_document_matches_filter_ordering_with_list_or_dict_document_value_raises_error[doc_value1->=] PASSED [ 92%]
test/utils/test_filters.py::test_document_matches_filter_ordering_with_list_or_dict_document_value_raises_error[doc_value1-<] PASSED [ 92%]
test/utils/test_filters.py::test_document_matches_filter_ordering_with_list_or_dict_document_value_raises_error[doc_value1-<=] PASSED [ 93%]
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

============================= 197 passed in 0.38s =============================
```

## Proposed PR Title & Body
**Title:** `Raise FilterError on ordering comparison with list or dict document values`

```markdown
Fixes #14350.

`_prepare_ordering_comparison` now raises `FilterError` when the document value is a `list` or `dict`, preventing raw `TypeError` leaks from ordering operators (`>`, `>=`, `<`, `<=`). Added unit tests in `test/utils/test_filters.py`.
```

## Full Diff
```diff
diff --git a/haystack/utils/filters.py b/haystack/utils/filters.py
index 166b2facc..80e64b603 100644
--- a/haystack/utils/filters.py
+++ b/haystack/utils/filters.py
@@ -154,6 +154,9 @@ def _prepare_ordering_comparison(
             return value, filter_value, False
         value, filter_value = _ensure_both_dates_naive_or_aware(value, filter_value)
 
+    if isinstance(value, (list, dict)):
+        msg = f"Document value can't be of type {type(value)} using operators '>', '>=', '<', '<='"
+        raise FilterError(msg)
     if isinstance(filter_value, list):
         msg = f"Filter value can't be of type {type(filter_value)} using operators '>', '>=', '<', '<='"
         raise FilterError(msg)
diff --git a/test/utils/test_filters.py b/test/utils/test_filters.py
index 7f615ceb9..f6e6452c0 100644
--- a/test/utils/test_filters.py
+++ b/test/utils/test_filters.py
@@ -800,6 +800,16 @@ def test_document_matches_filter_raises_error(filters):
         document_matches_filter(filters, document)
 
 
+@pytest.mark.parametrize("operator", [">", ">=", "<", "<="])
+@pytest.mark.parametrize("doc_value", [[1, 2, 3], {"a": 1}])
+def test_document_matches_filter_ordering_with_list_or_dict_document_value_raises_error(operator, doc_value):
+    document = Document(meta={"field_val": doc_value})
+    filters = {"field": "meta.field_val", "operator": operator, "value": 2}
+
+    with pytest.raises(FilterError):
+        document_matches_filter(filters, document)
+
+
 @pytest.mark.parametrize(
     "filters,expected_message",
     [

```
