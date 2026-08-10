# dedact

Forensic PDF analysis: de-redaction detection, document extraction, metadata analysis, and entity resolution.

## The problem

Redacted documents are common in FOIA releases, legal discovery, and investigative research — and redaction is applied inconsistently. Text sometimes survives underneath a black box that was meant to hide it; metadata sometimes reveals what the visible content doesn't; the same entity sometimes appears under slightly different names across a document set with no obvious link between them.

## What it does

dedact checks PDFs for redaction that didn't actually remove the underlying text (as opposed to just visually covering it), extracts document content and metadata that isn't always exposed by standard PDF readers, and resolves entity mentions across a document or document set so the same person or organization can be tracked consistently even when named inconsistently.

## Part of a system

dedact is the forensic-document layer supporting a larger cognitive-infrastructure stack. See [davidkirsch.me/builds](https://davidkirsch.me/builds) for the rest.
