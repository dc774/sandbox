# Voice-to-Text Card Sales Tracking Workflow

## Quick Start Guide

### Step 1: Set Up Your Google Sheet

1. Go to https://sheets.google.com
2. Create a new spreadsheet
3. Name it something like "Card Sales - [Month/Year]"
4. Set up these column headers in Row 1:
   - A1: **Sale Event**
   - B1: **Sheet #**
   - C1: **Card #**
   - D1: **Player/Item**
   - E1: **Price**
   - F1: **Sold**

### Step 2: Enable Voice Typing

1. In Google Sheets, go to **Tools > Voice Typing**
2. Or use keyboard shortcut: **Ctrl+Shift+S** (Windows) or **Cmd+Shift+S** (Mac)
3. A microphone icon will appear
4. Click it to start dictating

### Step 3: Dictate Your Sales

**Click into cell A2** (first data row) and start speaking:

**Say this pattern:**
```
"Chuck Tralies [TAB] 43 [TAB] 147 [TAB] D Baker [TAB] 1.00 [TAB] x [ENTER]"
```

**Translation:**
- Say the event name
- Say "tab" to move to next cell
- Say the sheet number
- Say "tab"
- Say the card number
- Say "tab"
- Say the player name (Google Sheets handles "D period Baker" well)
- Say "tab"
- Say the price (say "1.00" or "one dollar")
- Say "tab"
- Say "x" or "check" for sold
- Say "enter" or "new line" to go to next row

### Step 4: Voice Commands You'll Use

- **"tab"** - moves to next cell
- **"enter"** or **"new line"** - moves to next row
- **"period"** - adds a period (for initials like "D. Baker")
- **"dollar sign"** - adds $ if you want
- **"at sign"** - adds @ if you prefer that format

## Alternative Method: Dictate Full Entries

If tabs are awkward, try this:

**Click into cell D2** (Player/Item column) and dictate just names and prices:

```
"D Baker one dollar
Sheet 147 number seven D Baker one dollar sold
Sheet 137 number three H Uansley seventy five cents sold"
```

Then manually split into columns after a batch, or use find/replace.

## Tips for Better Accuracy

1. **Speak clearly but naturally** - don't over-enunciate
2. **Use numbers for card numbers** - "147" not "one four seven"
3. **Say "period" for initials** - "D period Baker"
4. **For prices:**
   - "25 cents" works fine
   - "one dollar" or "1.00" both work
   - Can also say "point 25" for $0.25
5. **Pause briefly between fields** before saying "tab"

## Clean-Up After Dictating

### Quick Formatting:
1. Highlight the Price column (E)
2. Format > Number > Currency
3. This converts "1.00" to "$1.00" automatically

### Add Checkmarks:
1. In the Sold column (F), you can type ✓ or x
2. Or use conditional formatting to turn "x" into ✓

### Sum Your Sales:
At the bottom of your Price column, add:
```
=SUM(E:E)
```
This gives you instant totals.

## Pro Tips

### For Repeating Sale Events:
If you're doing multiple sheets from "Claim Sale #43", just say the event name once at the top, then:
- Merge cells A2:A10 (however many cards from that event)
- Type or dictate "Claim Sale #43" once
- All those cards are now grouped under that sale

### For Quick Entry Mode:
1. Type the Sale Event and Sheet # manually for a batch
2. Use voice typing ONLY for: Card #, Player Name, Price
3. Put "x" marks manually after you complete the sale

### Keyboard Shortcuts:
- **Ctrl+Shift+S** - Start/stop voice typing
- **Tab** - Move to next cell (can press instead of saying it)
- **Enter** - Move to next row (can press instead of saying it)

## Sample Workflow in Action

**What you say:**
```
[Click cell A2]
"Claim Sale number 43 [TAB]
64 [TAB]
9 [TAB]
Ryne Sandberg [TAB]
point 25 [TAB]
x [ENTER]
[Google auto-moves to A3]
Claim Sale number 43 [TAB]
64 [TAB]
8 [TAB]
Pete Rose [TAB]
1.00 [TAB]
x [ENTER]"
```

**What appears in your sheet:**

| Sale Event      | Sheet # | Card # | Player/Item   | Price | Sold |
|----------------|---------|--------|---------------|-------|------|
| Claim Sale 43  | 64      | 9      | Ryne Sandberg | 0.25  | x    |
| Claim Sale 43  | 64      | 8      | Pete Rose     | 1.00  | x    |

## Troubleshooting

**Voice typing isn't working:**
- Make sure you're in Chrome browser (works best)
- Check microphone permissions in Chrome settings
- Try clicking the mic icon again

**"Tab" isn't working:**
- Google Sheets voice commands can be finicky
- Alternative: Just press Tab key on keyboard between fields
- Or dictate everything in one cell, then split later

**Names are misspelled:**
- Train Google by typing the name once manually
- It learns your vocabulary
- Common baseball names usually work well

**Want to go faster:**
- Skip the "Sold" column during dictation
- Add x marks manually after with keyboard
- Focus voice typing on the data that changes (card #, player, price)

## Advanced: Create a Template

Save time by creating a reusable template:

1. Set up column headers
2. Add formulas in bottom row for totals
3. Format Price column as currency
4. File > Make a Copy each time you need a new sales sheet
5. Name it with the date/event

## Print-Ready Formatting

Before printing:
1. File > Print
2. Choose "Fit to width"
3. Set gridlines to show
4. Add borders around cells if you want the ruled-paper look
5. Print or save as PDF

---

**Questions?** Just let me know what's not working and I can adjust the workflow.
