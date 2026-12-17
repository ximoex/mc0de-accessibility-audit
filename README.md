# mc0de-accessibility-audit 1.0.0

Review static accessibility indicators on one final HTML page.

Requires Node.js 18 or later. MIT. Run npm test in the extracted source directory.

    mc0de-accessibility-audit URL [--json] [--quiet] [--output PATH]
    mc0de-accessibility-audit --help
    mc0de-accessibility-audit --version

Example from the extracted folder

    node mc0de-accessibility-audit.cjs https://example.com/ --json

Use spaces between arguments. Quote paths with spaces. Prefix relative paths beginning with a dash with ./.
--quiet keeps final results. --json emits one object. --output requires a fresh path with an existing parent and creates JSON exclusively. Never use an existing file. A failed write can leave a partial file.

Exit 0 means complete without findings. Exit 2 indicates findings or incomplete coverage. Exit 1 indicates invalid arguments, fatal input or output failure. Check complete before interpreting an empty result. Numeric IDs preserve privacy at the cost of direct identification and can change between runs. Reports disclose counts and classifications. Keep reports and shell history private.


## Review indicators

AA-001 missing or empty html lang. AA-002 missing or empty title. AA-003 missing image alt. Empty alt is accepted but does not establish decorative intent. AA-004 repeated nonempty ID, once per repeat. AA-005 input without accessible name evidence. Hidden, submit, reset, button and image inputs are excluded. Checks look for nonempty aria-label, aria-labelledby referring to text, a matching explicit label or an enclosing text label.

Record numbers follow element order. Zero means the page itself. Static evidence cannot establish WCAG conformance. No contrast, keyboard, browser layout, screen-reader, link or privacy testing. Rendered checks are deferred.

Only audit a public HTTP(S) page you are authorized to check. Avoid credentials, sensitive query values and private URLs. Requests disclose your IP and requested paths to servers. No cookies or credentials are forwarded. No browser, JavaScript execution or asset downloads. Robots is checked per origin before fetching. All DNS answers must be public. Redirects are limited to five, with no HTTPS downgrade. Failures, blocked pages and non-HTML responses are incomplete.

Limits are 100 sequential requests including robots, at least 250 ms between starts per origin, 10 seconds per request including DNS and 60 seconds overall for fetching. Decoded bodies are capped at 2 MiB for pages and 512 KiB for robots. At most five robots redirects. HTML parsing is static UTF-8 with basic and numeric entities, up to 50000 elements, 100000 attributes, nesting depth 256 and 65536 characters per tag. Browser error recovery and dynamic changes may produce different results. Reports use numeric hop, origin, path and record identifiers.


## Links

- Website: [mc0de.com](https://mc0de.com/)
- Source code: [github.com/ximoex/mc0de-accessibility-audit](https://github.com/ximoex/mc0de-accessibility-audit)
- npm: [npmjs.com/package/mc0de-accessibility-audit](https://www.npmjs.com/package/mc0de-accessibility-audit)

© 2026 mC0de. Released under the MIT License.
