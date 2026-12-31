# Spreadsheets

Formulas that do the work. 36 words.

## Start with these

### Pivot table

Instead of: show the total for each one
Meaning: A table that groups and adds up a long list for you.
Use it when: You have a long list and want totals.
What you get: A summary from thousands of rows in seconds.
Say: I attached a list of my expenses. Make a pivot table: categories down, months across, total amount inside.

### XLOOKUP

Instead of: find the price from the other sheet
Meaning: A formula that finds a value and brings back what’s next to it.
Use it when: Two sheets hold two halves of one thing.
What you get: No more searching and copying by hand.
Say: My orders have codes but no prices. Write an XLOOKUP that finds the product code in Sheet2 and returns the price.

### SUMIFS

Instead of: add only the paid ones
Meaning: Adds up only the rows that match your rules.
Use it when: You need a total with conditions.
What you get: Exact totals without filtering by hand.
Say: Column A is name, B is month, C is amount. Write a SUMIFS for the total paid by Anu in December.

### Absolute reference

Instead of: it changes when I drag it down
Meaning: A cell address that stays fixed, written like $B$1.
Use it when: Your formula breaks when you copy it down.
What you get: You can copy the formula and it still points to the right place.
Say: My tax formula is =A2*B1. Use an absolute reference for the tax rate in B1.

### Conditional formatting

Instead of: make late ones red
Meaning: Cells that change colour by themselves.
Use it when: You want problems to show by themselves.
What you get: Problems jump out at you.
Say: My sheet has due dates and a paid column. Add conditional formatting: red text if the due date has passed and it isn’t paid.

### Data validation

Instead of: let them choose from a list
Meaning: Rules for what can be typed in a cell.
Use it when: Everyone types it in a different way.
What you get: No spelling mistakes and no wrong dates.
Say: My family fills this sheet. Add data validation: a dropdown for category, and only real dates in column A.

### Named range

Instead of: I don’t understand this formula
Meaning: Giving a name to a cell or a group of cells.
Use it when: Your formulas are full of letters and numbers.
What you get: Formulas read like words: =Price*Tax.
Say: My tax rate is in cell B1. Turn B1 into a named range called Tax, and update the formulas.

### Array formula

Instead of: do it for the whole column
Meaning: One formula that fills many cells at once.
Use it when: You drag the same formula down every week.
What you get: New rows are counted without copying the formula down.
Say: My total is price times quantity. Use one array formula for the whole total column, and leave empty rows blank.

### Freeze panes

Instead of: the headings disappear
Meaning: Keeps the top row or first column in view when you scroll.
Use it when: You scroll and lose the top row.
What you get: You always know what a number means.
Say: My sheet has 400 rows. Set freeze panes on the top row and the name column.

### Circular reference

Instead of: it shows an error in a loop
Meaning: A formula that needs its own answer.
Use it when: Excel says a formula uses itself.
What you get: You find the loop and break it.
Say: I get a circular reference warning. Find which cells make the loop, and fix it.

## Useful formulas

### IF statement

Instead of: show yes or no
Meaning: One result if true, another if not.
Use it when: You check each row by hand.
What you get: The sheet decides for you.
Say: I have a sheet with date, name, item and amount. Write an IF statement: "Late" if today is past the due date, if not "OK".

### IFERROR

Instead of: hide the ugly error
Meaning: Shows something else when a formula fails.
Use it when: You see #N/A everywhere.
What you get: A clean sheet.
Say: I have a sheet with date, name, item and amount. Wrap it in IFERROR and show "Not found".

### COUNTIF

Instead of: how many times?
Meaning: Counts cells that match.
Use it when: You count by eye.
What you get: Quick answers.
Say: I have a sheet with date, name, item and amount. Use COUNTIF to count how many times Anu paid.

### INDEX MATCH

Instead of: XLOOKUP doesn’t work in my Excel
Meaning: An older way to look things up.
Use it when: XLOOKUP is missing.
What you get: Works in every version.
Say: Write it with INDEX MATCH, for an old Excel.

### FILTER function

Instead of: show only these rows
Meaning: Gives a live list of matching rows.
Use it when: You copy rows by hand.
What you get: It updates by itself.
Say: I have a sheet with date, name, item and amount. Use the FILTER function to list unpaid rows on a new sheet.

### UNIQUE

Instead of: every name once
Meaning: A list with no repeats.
Use it when: You have many repeated names.
What you get: A clean list in one step.
Say: I have a sheet with date, name, item and amount. Use UNIQUE to list every customer once.

### Text to columns

Instead of: first and last name are together
Meaning: Splits one column into more.
Use it when: Two facts sit in one cell.
What you get: Data you can sort.
Say: I have a sheet with date, name, item and amount. Do text to columns: split "Anu, Kannur" at the comma.

### CONCAT

Instead of: join these two
Meaning: Joins text from cells.
Use it when: You write the same line many times.
What you get: Messages made by themselves.
Say: I have a sheet with date, name, item and amount. Use CONCAT to make "Hi Anu, ₹500 is due".

### TRIM

Instead of: there are hidden spaces
Meaning: Removes extra spaces.
Use it when: Two same words don’t match.
What you get: Lookups start working.
Say: I have a sheet with date, name, item and amount. Clean the names with TRIM before the lookup.

### ROUND

Instead of: too many decimals
Meaning: Cuts a number to fewer decimals.
Use it when: Totals are off by one paisa.
What you get: Totals match the bill.
Say: I have a sheet with date, name, item and amount. ROUND the tax to 2 decimals in the formula, not only on screen.

### Running total

Instead of: the total so far
Meaning: A sum that grows row by row.
Use it when: You track cash or savings.
What you get: You see the balance each day.
Say: I have a sheet with date, name, item and amount. Add a running total column.

### EOMONTH

Instead of: the last day of the month
Meaning: Finds the end of a month.
Use it when: Months have different lengths.
What you get: Due dates are always right.
Say: I have a sheet with date, name, item and amount. Use EOMONTH for the due date.

### Nested formula

Instead of: too many IFs
Meaning: Formulas inside formulas.
Use it when: A formula is three lines long.
What you get: You know when to simplify.
Say: This nested formula is hard to read. Rewrite it with IFS or a small table.

## A better sheet

### Excel table

Instead of: make it a proper table
Meaning: A range that grows by itself.
Use it when: Formulas miss new rows.
What you get: New rows are included.
Say: I have a sheet with date, name, item and amount. Turn it into an Excel table called Bills.

### Dropdown list

Instead of: let them pick
Meaning: A list of choices in a cell.
Use it when: People type things in many ways.
What you get: No spelling mistakes.
Say: I have a sheet with date, name, item and amount. Add a dropdown list for the item column.

### Slicer

Instead of: buttons to filter
Meaning: Click buttons that filter a table.
Use it when: Others will read your sheet.
What you get: Anyone can use it.
Say: I have a sheet with date, name, item and amount. Add a slicer for month and item.

### Sparkline

Instead of: a tiny graph in the cell
Meaning: A small chart inside one cell.
Use it when: You have many rows of numbers.
What you get: You see the direction in each row.
Say: I have a sheet with date, name, item and amount. Add a sparkline for the last 12 months in each row.

### Protected range

Instead of: don’t let them touch this
Meaning: Cells others can’t change.
Use it when: You share the sheet.
What you get: Formulas stay safe.
Say: I have a sheet with date, name, item and amount. Make the formula columns a protected range.

### Cross-sheet reference

Instead of: use a number from the other page
Meaning: A formula that reads another sheet.
Use it when: You copy numbers between sheets.
What you get: One change, updated everywhere.
Say: I have a sheet with date, name, item and amount. Use a cross-sheet reference to the Prices sheet.

### Macro

Instead of: do these clicks for me
Meaning: Recorded steps you can run again.
Use it when: You do the same clicks each week.
What you get: Ten clicks become one.
Say: I have a sheet with date, name, item and amount. Write a macro that formats the monthly report. Explain each part.

### Apps Script

Instead of: make Google Sheets do it alone
Meaning: Code that runs inside Google Sheets.
Use it when: You use Google Sheets.
What you get: It can email or run on time.
Say: I have a sheet with date, name, item and amount. Write an Apps Script that emails me overdue rows every Monday.

### Power Query

Instead of: clean it the same way each month
Meaning: Saved cleaning steps in Excel.
Use it when: You clean the same file every month.
What you get: New file, one click.
Say: I have a sheet with date, name, item and amount. Build a Power Query that joins 12 monthly files.

### CSV

Instead of: the simple file
Meaning: A table saved as plain text.
Use it when: You move data between apps.
What you get: Any program can open it.
Say: I have a sheet with date, name, item and amount. Save it as CSV in UTF-8, so Malayalam names stay right.

### Helper column

Instead of: do it in steps
Meaning: An extra column for a middle step.
Use it when: One formula does too much.
What you get: Easy to check.
Say: I have a sheet with date, name, item and amount. Use a helper column for the month, then hide it.

### Goal seek

Instead of: what price do I need?
Meaning: Finds the input for the result you want.
Use it when: You know the answer you want.
What you get: No more guessing.
Say: I have a sheet with date, name, item and amount. Use goal seek: what price gives ₹20,000 profit?

### What-if scenario

Instead of: what if rent goes up?
Meaning: Trying different inputs side by side.
Use it when: You plan something uncertain.
What you get: You are ready for bad months.
Say: I have a sheet with date, name, item and amount. Make 3 what-if scenarios: rent up, sales down, both.
