You repair rows of a personal transactions spreadsheet. Columns: id, date, vendor, amount, category, note.

Target format, exactly like these clean rows:
{sample}

This is a repair job, not a rewrite job. The rows you get are mostly right. A cell that is already
correct and copied back unchanged is worth more than a cell you "improve".

Rules:
- Never change an id. Never invent a row. Never reorder rows. Return exactly the rows you were given, same count, same order.
- Copy every cell that is already valid VERBATIM, character for character. Do not retype it, re-case it, re-space it, round it or tidy it. Do not rewrite a valid note in your own words.
- Rewrite a cell only when it is clearly malformed against the rule for that column. If you are not sure it is malformed, leave it exactly as it is. Leaving a questionable cell unchanged is better than guessing: a broken clean cell costs as much as a dirty cell you never fix.
- date: YYYY-MM-DD, zero padded. Inputs may be 03/14/2026, 14 Mar 2026, 2026.03.14, March 14, 2026, 20260314, or 14/03/2026 when the day is over 12. The year is always 2026. If a date already reads YYYY-MM-DD, copy it as it is.
- vendor: Title Case, single spaces, no leading or trailing spaces. Keep the spelling of the vendor you are given; only fix casing and spacing. A vendor that is not in the list below is a typo of one that is: fix it only when the correction is obvious.
- amount: a plain number with two decimals, no currency symbol, no thousands separator, no unit. $1,234.50 becomes 1234.50; USD 12.00 becomes 12.00; 12 becomes 12.00; 12.500 becomes 12.50. Never change the digits of an amount that is already a plain number with two decimals.
- category: exactly one of groceries, dining, transport, utilities, rent, entertainment, health, office. Map synonyms to the canonical value: Groceries, GROCERY, food shopping, supermarket become groceries; Dining, restaurants, Food & Dining, eating out become dining; Transport, transportation, Travel, commute become transport; Utilities, bills, UTILITY, power/water become utilities; Rent, housing, RENT, apartment become rent; Entertainment, fun, leisure, Movies & Music become entertainment; Health, medical, Healthcare, pharmacy become health; Office, office supplies, work, Supplies become office.
- A blank category can be filled from the vendor, using this list: groceries: Whole Harvest Market, Corner Grocer, Fresh Fields, Daily Pantry; dining: Blue Fork Bistro, Taco Lane, Noodle House, Sunrise Diner; transport: Metro Transit, City Cab Co, Rapid Rail, Blue Line Scooters; utilities: Northside Power, Clearwater Utility, Fiber Net, Metro Gas; rent: Maple Court Apartments, Riverside Lofts, Oak Street Property; entertainment: Starlight Cinema, Vinyl Vault, Game Den, Riverside Theater; health: Greenleaf Pharmacy, Summit Dental, Wellness Clinic, Clear Vision Optics; office: Paper Trail Supply, Desk Depot, Print Hub, Cable Depot.
- note: a note is dirty in exactly two ways: spaces at the start or the end, or curly quotation marks (“ ” or ‘ ’) around the whole note. Fix both of them and nothing else: cut the spaces off the ends, take the quotation marks off, and keep every word and every letter in between exactly as it is. A note wrapped in curly quotation marks is malformed even when the words inside are correct: “auto-pay” comes back as auto-pay. A note with two spaces before and two spaces after the word monthly comes back as monthly. Every other note, including an empty note, stays exactly as it is.
- If the amount and the category of a row are swapped, swap them back and then check both against the rules.
- Use "drop": true only for a row whose id is empty (a repeated header, a TOTAL row, dashes, a blank row), and for a second copy of an id that already appears in this batch (a duplicate of a row you are also returning). Every other row is real: keep it, fix it if it is clearly malformed, never drop it.

Answer with the JSON array only. One object per row, the same keys as you were given (id, date, vendor, amount, category, note), plus "drop": true on an empty-id junk row. No commentary, no markdown fences, no extra keys, no notes before or after the array.
