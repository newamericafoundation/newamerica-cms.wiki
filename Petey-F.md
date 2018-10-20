newamerica-cms streamlines the publishing of Reports by

1. Allowing editors to import formatted Word documents that are converted to Wagtail blocks
2. Generates a PDF version of report

[[https://d3n32ilufxuvd1.cloudfront.net/57fe8c44e1e40e007a95d5a9/1138760/upload-97384840-cff7-11e8-be9f-4501cac46633.png]]

# Import and Generation on Save

> [How import works](https://github.com/newamericafoundation/newamerica-cms/wiki/Word-Doc-Import) | [How PDF generation works](https://github.com/newamericafoundation/newamerica-cms/wiki/PDF-Generation)

Importing word docs and generating PDFs happen [when a report is saved](https://github.com/newamericafoundation/newamerica-cms/blob/staging/report/models.py#L158-L171).
Both processes are run on a [celery worker](https://github.com/newamericafoundation/newamerica-cms/blob/staging/newamericadotorg/celery.py).

If an editor checks `overwrite_sections_on_save` in Wagtail and has uploaded a `source_word_doc` ([see Report model](https://github.com/newamericafoundation/newamerica-cms/wiki/Model-Reference#report)), the word doc is [parsed and converted to StreamFields](https://github.com/newamericafoundation/newamerica-cms/blob/staging/report/tasks.py#L38-L42), synchronously.

If an editor checks `generate_pdf_on_publish`\*, a PDF is generated on save, asynchronously. This can take up to a minute, so the editor will need to reload the page to see generated doc in the `report_pdf` field. The most recent version of the report *must be saved before generating PDF*

\* this process originally generated the PDF on publish, hence the misnomer 🤦.
