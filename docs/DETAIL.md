# CARSI literature browser

Subscribed literature access for DSH through a dedicated Chrome profile, so the agent works inside
the campus institutional session instead of collecting open-access copies.

## Functionality

- `papers_search` queries IEEE Xplore, Springer Nature Link, ScienceDirect, CNKI (中国知网), or
  Wanfang (万方) and returns normalized records with an access state per item; a `publishers` list
  merges the hits by DOI.
- `papers_fetch` downloads one PDF through the same session, verifies the `%PDF-` signature, counts
  pages with `pdfinfo`, writes `year-firstAuthor-title.pdf` under `downloadDir`, and appends a line to
  `carsi-audit.jsonl`.
- `papers_export` writes the session's records as BibTeX, RIS, or GB/T 7714, and `papers_enrich`
  fills missing authors, venue, and year from Crossref by DOI; `papers_zotero` writes them into the
  local Zotero library.
- `ref_audit` checks a `.bib`, LaTeX `\bibitem`, or numbered reference list against Crossref entry by
  entry; `ref_format` emits GB/T 7714 entries with Crossref backfill.
- `campus_status` / `campus_mark` record the campus egress addresses and tell later whether the
  machine is still on the campus network.
- `papers_access` reports whether a publisher recognizes the subscription, shows a paywall, or is
  serving a robot challenge.
- `papers_login` opens the institutional sign-in entry and hands the window to the user; credentials
  are never typed, stored, or replayed.
- `papers_status`, `papers_doctor`, `papers_open`, and `papers_eval` expose the browser itself: state,
  a self-check of the whole stack, navigation, and page-context JavaScript for databases without an
  adapter.

## Usage

1. Call `papers_status` to see whether the research browser is running.
2. Call `papers_search` with a query and a publisher (or a `publishers` list).
3. Call `papers_fetch` with the record id (IEEE article number, ScienceDirect PII, CNKI/Wanfang
   record id, or article URL).
4. If `papers_access` reports a sign-in or a challenge, complete it in the browser window that comes
   forward; the waiting call continues on its own within 90 seconds.

## Limitations

- Sessions live in one dedicated profile, so each publisher may need one manual sign-in, repeated when
  the publisher expires the session.
- Robot checks are completed by the user; the plugin only notifies and waits.
- IEEE exposes no Highwire citation tags, so file naming depends on the record cached from the search.
- Wanfang PDF download requires an institutional account balance; an exhausted balance is reported as
  an error rather than retried.
- Every request is paced, and a process stops after `maxDownloads` files (30 by default).

## Compatibility

Requires DeepSeek Harness `0.4.1-alpha.2` or newer (`engines.dsh` is `^0.4.1-alpha.2`). The plugin uses
only the host's `ctx.tools.register` and `ctx.effect`.
