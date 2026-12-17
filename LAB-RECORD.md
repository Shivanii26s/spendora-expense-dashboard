# Spendora — Program 05 Lab Record

## Project objective
Build a browser-based personal expense tracker with a responsive interface, validated expense entry, category management, persistent storage, monthly analytics and CSV export.

## Prompt sequence and implementation notes
1. **Scaffold:** Create a responsive app shell with navigation, overview, transactions and categories views, a clear empty state and separate styling.  
   *Note:* Established the navigation and visual structure before implementing data features.
2. **Expense form:** Add amount, category, date and note fields. Default the date to today; require amount greater than zero and a category; limit notes to 120 characters.  
   *Note:* Validation prevents incomplete or invalid expense records.
3. **Transaction list:** Display entries newest-first with category tags and a delete action that asks for confirmation.  
   *Note:* The list provides a quick way to review and remove records.
4. **Data layer and categories:** Store expenses and categories as JSON in localStorage. Seed Food, Transport, Bills, Shopping, Entertainment and Other. Allow categories to be added, renamed and recoloured; block deletion while a category is in use.  
   *Note:* Data remains available after reloading the same browser.
5. **Analytics and export:** Add current-month totals, top category, a six-month spending chart, a category donut chart and CSV download.  
   *Note:* Analytics are calculated from the stored expense records.

## Data model
- Expense: `{ id, amount, category, date, note }`
- Category: `{ id, name, color }`

## Five-sentence reflection
I built the project in layers, beginning with the interface and then adding the expense data model and entry workflow. Input validation helps prevent invalid amounts and missing categories. Browser localStorage keeps expenses and categories available after a page reload on the same device and browser. The analytics layer summarizes monthly spending and makes category patterns easier to understand, while CSV export allows records to be opened in a spreadsheet. The data and persistence layer required the most careful checking because category references must remain consistent with saved expenses.

## Verification checklist
- [ ] Add a valid expense and confirm it appears in the list.
- [ ] Try an amount of zero and confirm it is rejected.
- [ ] Reload the page and confirm the expense remains.
- [ ] Delete an expense and confirm a confirmation prompt appears.
- [ ] Add, edit and recolour a category.
- [ ] Attempt to delete a category in use and confirm deletion is blocked.
- [ ] Confirm monthly totals and both charts update after adding expenses.
- [ ] Export CSV and verify its headers and rows.
- [ ] Open the deployed public URL on another device/browser.

## Sample CSV
A sample CSV file is included as `sample-expenses.csv`.
