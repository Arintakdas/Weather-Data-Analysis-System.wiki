# FAQ

Q: The program fails to build with "undefined reference" to math functions.
A: Link the math library with `-lm` (e.g., `gcc ... -lm`).

Q: Parser complains about missing columns.
A: Ensure your CSV header matches the expected field names in [Data Format](Data-Format.md), or update the parser mapping.

Q: How do I add images/screenshots to the wiki?
A: Upload images using the wiki editor's "Attach file" button or add them to the wiki git repo. Reference images by relative path in Markdown.

Q: I want JSON output instead of text. Is it supported?
A: There may be a JSON output option. If not, add a JSON formatter in `src/output.c` and expose the option in `main.c`.

Q: How to handle very large CSV files?
A: Consider streaming parsing (row-by-row, avoid loading everything into memory) and compile with optimizations `-O2`. Also ensure available disk space for temporary files.

If your question isn't here, open an issue and we'll add it to this FAQ.