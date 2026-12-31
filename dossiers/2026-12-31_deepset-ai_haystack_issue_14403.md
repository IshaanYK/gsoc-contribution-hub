# GSoC Contribution Dossier: `deepset-ai/haystack` #14403

- **Organization**: AI / NLP Open Source
- **Upstream Issue**: [DOCXToDocument drops right-to-left text inside w:dir / w:bdo](https://github.com/deepset-ai/haystack/issues/14403)
- **Prepared Branch**: [`IshaanYK:gsoc/fix-14403-docxtodocument-drops-right-to-left-t`](https://github.com/IshaanYK/haystack/tree/gsoc/fix-14403-docxtodocument-drops-right-to-left-t)
- **Status**: Ready for Review (Tests Passed)
- **1-Click Open Upstream PR**: [Create Pull Request on GitHub](https://github.com/deepset-ai/haystack/compare/main...IshaanYK:gsoc/fix-14403-docxtodocument-drops-right-to-left-t?expand=1)

## Root Cause Analysis
`_RUN_CONTAINER_TAGS` in `haystack/components/converters/docx.py` lists inline wrappers whose runs `DOCXToDocument` descends into, omitting `w:dir` and `w:bdo`. As a result, runs inside directional or bidirectional override wrappers within a paragraph were skipped.

## Modified Files
- `haystack/components/converters/docx.py`
- `test/components/converters/test_docx_file_to_document.py`

## Local `pytest` Verification
```text
t tag and custom XML] PASSED [ 72%]
test/components/converters/test_docx_file_to_document.py::TestDOCXToDocument::test_run_reads_runs_inside_inline_wrappers[markdown-tracked insertion and deletion] PASSED [ 74%]
test/components/converters/test_docx_file_to_document.py::TestDOCXToDocument::test_run_reads_runs_inside_inline_wrappers[markdown-moved text] PASSED [ 76%]
test/components/converters/test_docx_file_to_document.py::TestDOCXToDocument::test_run_reads_runs_inside_inline_wrappers[markdown-filled content controls, not a placeholder] PASSED [ 78%]
test/components/converters/test_docx_file_to_document.py::TestDOCXToDocument::test_run_reads_runs_inside_inline_wrappers[markdown-smart tag and custom XML] PASSED [ 80%]
test/components/converters/test_docx_file_to_document.py::TestDOCXToDocument::test_run_formats_a_link_inside_a_tracked_insertion PASSED [ 81%]
test/components/converters/test_docx_file_to_document.py::TestDOCXToDocument::test_run_does_not_repeat_a_text_box_that_has_a_vml_fallback PASSED [ 83%]
test/components/converters/test_docx_file_to_document.py::TestDOCXToDocument::test_run_reads_a_table_inside_a_text_box PASSED [ 85%]
test/components/converters/test_docx_file_to_document.py::TestDOCXToDocument::test_run_formats_links_inside_a_text_box PASSED [ 87%]
test/components/converters/test_docx_file_to_document.py::TestDOCXToDocument::test_run_reads_text_inside_a_content_control PASSED [ 89%]
test/components/converters/test_docx_file_to_document.py::TestDOCXToDocument::test_run_reads_a_table_inside_a_content_control PASSED [ 90%]
test/components/converters/test_docx_file_to_document.py::TestDOCXToDocument::test_run_skips_a_block_content_control_that_shows_its_placeholder PASSED [ 92%]
test/components/converters/test_docx_file_to_document.py::TestDOCXToDocument::test_link_extraction_in_table[markdown-[docs](https://example.com/reference)-markdown] PASSED [ 94%]
test/components/converters/test_docx_file_to_document.py::TestDOCXToDocument::test_link_extraction_in_table[markdown-[docs](https://example.com/reference)-csv] PASSED [ 96%]
test/components/converters/test_docx_file_to_document.py::TestDOCXToDocument::test_link_extraction_in_table[plain-docs (https://example.com/reference)-markdown] PASSED [ 98%]
test/components/converters/test_docx_file_to_document.py::TestDOCXToDocument::test_link_extraction_in_table[plain-docs (https://example.com/reference)-csv] PASSED [100%]

============================= 55 passed in 2.24s ==============================
```

## Proposed PR Title & Body
**Title:** `Preserve text inside w:dir and w:bdo in DOCXToDocument`

```markdown
Fixes #14403

Includes `dir` and `bdo` in `_RUN_CONTAINER_TAGS` in `DOCXToDocument` so runs wrapped in right-to-left or bidirectional override elements are extracted in reading order, and adds a unit test covering both elements.
```

## Full Diff
```diff
diff --git a/haystack/components/converters/docx.py b/haystack/components/converters/docx.py
index e146d73b6..857590126 100644
--- a/haystack/components/converters/docx.py
+++ b/haystack/components/converters/docx.py
@@ -37,7 +37,7 @@ _PLACEHOLDER_TAG = f"{{{_WORD_NS}}}showingPlcHdr"
 # A tracked deletion (`w:del`) and the old place of moved text (`w:moveFrom`) are not
 # shown, so they are left out.
 _RUN_CONTAINER_TAGS = frozenset(
-    f"{{{_WORD_NS}}}{name}" for name in ("ins", "moveTo", "smartTag", "customXml", "fldSimple")
+    f"{{{_WORD_NS}}}{name}" for name in ("ins", "moveTo", "smartTag", "customXml", "fldSimple", "dir", "bdo")
 )
 
 # A Markdown table row ends at a line break and its columns are separated by pipes, so
diff --git a/test/components/converters/test_docx_file_to_document.py b/test/components/converters/test_docx_file_to_document.py
index 195bdece9..608c8fee1 100644
--- a/test/components/converters/test_docx_file_to_document.py
+++ b/test/components/converters/test_docx_file_to_document.py
@@ -204,6 +204,21 @@ class TestDOCXToDocument:
         assert isinstance(new_converter, DOCXToDocument)
         assert new_converter.table_format == DOCXTableFormat.MARKDOWN
 
+    def test_dir_and_bdo_text_preserved(self, docx_converter):
+        document = docx.Document()
+        paragraph = document.add_paragraph("Hello ")
+        paragraph._p.append(
+            parse_xml(f'<w:dir {_NAMESPACE_DECLARATIONS} w:val="rtl"><w:r><w:t>שלום</w:t></w:r></w:dir>')
+        )
+        paragraph._p.append(
+            parse_xml(f'<w:bdo {_NAMESPACE_DECLARATIONS} w:val="ltr"><w:r><w:t> world</w:t></w:r></w:bdo>')
+        )
+        buffer = io.BytesIO()
+        document.save(buffer)
+
+        output = docx_converter.run(sources=[ByteStream(data=buffer.getvalue())])
+        assert output["documents"][0].content == "Hello שלום world"
+
     def test_run(self, test_files_path, docx_converter):
         """
         Test if the component runs correctly

```
