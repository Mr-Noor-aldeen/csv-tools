# Small pages for messy spreadsheets

Thirty-six single-purpose pages that each do one job on a spreadsheet file. No install, no account, no upload: the file is read in the browser and nothing leaves the machine.

- Live index: https://mr-noor-aldeen.github.io/csv-tools/
- Every page is its own repository, with a `test.js` that runs under plain node.

- [CSV that survives Excel](https://mr-noor-aldeen.github.io/excelproof-csv/) - Keeps the leading zeros, the long invoice numbers, the dates you wrote and the accents, so the file opens as written.
- [Fix a column of mixed dates](https://mr-noor-aldeen.github.io/datefix-csv/) - Turns 12/03/2026, 3 Mar 2026, 45363 and 2026-02-28 into one ISO date, and marks the values that could be read two ways.
- [Join two CSV files](https://mr-noor-aldeen.github.io/sheetmerge/) - Pull columns from one file into another by a key column, and see how many rows did not match before you trust the result.
- [Clean an email list](https://mr-noor-aldeen.github.io/emailclean/) - Removes duplicates the way mail providers see them, names every entry it dropped and why, flags role mailboxes and typos.
- [Reshape a CSV to a template](https://mr-noor-aldeen.github.io/headermap/) - Paste the header a client or portal demands and get the file in that order, with blanks where you have no data.
- [Find duplicate rows](https://mr-noor-aldeen.github.io/dupefinder/) - Choose the columns that make a row the same row, see the groups that repeat, and take back a file with the copies gone.
- [Turn written money into numbers](https://mr-noor-aldeen.github.io/numberfix/) - $1,240.50, 1.240,50 €, (500) and 12% in one column, turned into plain numbers, with anything unreadable named.
- [What changed between two files](https://mr-noor-aldeen.github.io/sheetdiff/) - Compare last week's export with this week's: new rows, rows that disappeared, and the cells that changed.
- [Split a column, or join columns back](https://mr-noor-aldeen.github.io/splitmerge/) - "Smith, Ali" into first and last name, or three address columns into one line, using the separator you pick.
- [Group rows and total them](https://mr-noor-aldeen.github.io/groupby/) - One row per region, customer or month, with a count and a real total, and a note on every cell it could not read as a number.
- [Keep the rows that match](https://mr-noor-aldeen.github.io/rowfilter/) - Filter by a column, a condition and a value, combine several with and/or, and download only the rows you kept.
- [Sort by several columns](https://mr-noor-aldeen.github.io/multisort/) - City, then amount largest first, then date.
- [Find and replace, with the changes on show](https://mr-noor-aldeen.github.io/findreplace/) - Replace a name or a code across one column or every column, with every change listed before you download.
- [JSON to CSV, nested objects flattened](https://mr-noor-aldeen.github.io/json2csv/) - Paste an API response: nested objects become dotted columns, lists become one cell, missing fields stay blank.
- [CSV to JSON](https://mr-noor-aldeen.github.io/csv2json/) - One object per row, numbers as numbers, leading zeros kept as text, and dotted headers optionally nested.
- [Clean the characters you cannot see](https://mr-noor-aldeen.github.io/texttrim/) - Non-breaking spaces, zero-width characters, stray tabs and curly quotes, removed with every change shown.
- [Change case without breaking the names](https://mr-noor-aldeen.github.io/casefix/) - Upper, lower, title or sentence case on a column, with O'Brien, Anne-Marie and McDonald handled.
- [Pull the contacts out of a text column](https://mr-noor-aldeen.github.io/extract/) - Email addresses, phone numbers, links and dates lifted out of notes into their own columns.
- [Compare two lists](https://mr-noor-aldeen.github.io/listmatch/) - What is in both, what is only in the first, what is only in the second, with repeats counted.
- [Fixed-width text to CSV](https://mr-noor-aldeen.github.io/fixedwidth/) - Old reports lined up with spaces: the column cuts are worked out from the text and drawn on a ruler.
- [Change the delimiter](https://mr-noor-aldeen.github.io/delimswitch/) - Tab separated pastes, semicolon exports and pipe dumps into a comma CSV, or back, with the quoting kept right.
- [Make every ID the same length](https://mr-noor-aldeen.github.io/idpad/) - Pad with zeros or cut to fit, keeping the end or the start, with every change listed.
- [Remove blank rows and empty columns](https://mr-noor-aldeen.github.io/blankrows/) - The rows with nothing in them and the columns with a header and no data, or only the rows with no value in a key column.
- [Every phone number in one format](https://mr-noor-aldeen.github.io/phonefix/) - Brackets, dashes, a leading zero, a double-zero prefix, a country code, an extension: all of it rewritten to one format, with the rows it could not read named.
- [A blank CSV template from a list of headers](https://mr-noor-aldeen.github.io/templatecsv/) - Type the columns an import asks for, or take the header row out of an existing file, and get a blank file with exactly those columns, in the separator Excel wants.
- [Markdown table to CSV, and back](https://mr-noor-aldeen.github.io/mdtable/) - A table pasted out of a wiki or a README becomes a file you can open in a spreadsheet, and a CSV becomes a table with the pipes and the alignment row.
- [Percentages, fractions and ratios as numbers](https://mr-noor-aldeen.github.io/percentfix/) - 12.5%, 3/4, 1:4, one in four, 1.234,5 %: one column of shares read as plain decimals a formula can use, with the rows it could not read named.
- [Split a name column, or join one](https://mr-noor-aldeen.github.io/namesplit/) - One column of written names into first, middle, last and suffix, with van der kept together and one-word cells reported, or those columns joined back into one name.
- [Drop the index column an export leaves behind](https://mr-noor-aldeen.github.io/indexdrop/) - Unnamed: 0, Index, level_0: the counting column a pandas or Excel export adds, found and removed before it becomes a field in someone's database.
- [Stack several CSV files into one](https://mr-noor-aldeen.github.io/stackcsv/) - Twelve monthly exports into one file with a single header row, columns matched by name even when the files order them differently.
- [Find the rows whose column count is wrong](https://mr-noor-aldeen.github.io/raggedrows/) - The rows holding too few or too many values for the header, named by row number, with the extra values shown before anything is trimmed.
- [One value for yes and no](https://mr-noor-aldeen.github.io/boolfix/) - Yes, TRUE, Y, 1, on and their opposites turned into one value in a column, so a flag imports as a flag instead of a mix of text and numbers.
- [Flip a table: rows become columns](https://mr-noor-aldeen.github.io/transposecsv/) - A table built the wrong way round, months down the side and regions across the top, turned over so a chart or an import takes it.
- [Split one column into several](https://mr-noor-aldeen.github.io/splitcolumn/) - An address with commas in one cell, a list of tags in another: split on the separator that is already there, with a limit that keeps the rest.
- [Wide to long: one row per value](https://mr-noor-aldeen.github.io/unpivot/) - A column per month turned into a row per month, with the columns that identify the record kept on every line, for a chart, a pivot or a database.
- [Do the totals add up?](https://mr-noor-aldeen.github.io/sumcheck/) - Every row checked against the columns that should make its total, with the rows that are off named by row number and the difference beside them.

## Running one yourself

```
git clone https://github.com/Mr-Noor-aldeen/sumcheck.git
cd sumcheck
node test.js
```

Then open `index.html` in that folder. There is nothing to install and no build step: two plain scripts and one page.

## How they are built

Each page is one `index.html`, one `core.js` with the work in it, and one `app.js` that wires the page to it. `test.js` checks `core.js` under node with nothing but the standard library. No dependencies, no network calls, no analytics.
