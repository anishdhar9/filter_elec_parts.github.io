BOM EXPLORER - OFFLINE

1. Keep index.html and xlsx.full.min.js together.
2. Open index.html in Edge or Chrome.
3. Choose the BOM export and search.

MACHINE DETECTION
- The machine is detected automatically from the top-level item number's
  prefix. The item number and its description are read from the row a few
  lines below the header - the same row the SPN/PN/type get parsed from -
  not from the "Item: Item No.:" title line above the header (that line is
  only used as a fallback, for a flat BOM with no Level column). There is no
  Machine or Worksheet picker to set by hand:
    7-100-xxxx => GFB
    7-230-xxxx => HSG
    7-260-xxxx => Mills
    7-700-xxxx => Coater
- If the prefix isn't one of these, the tool shows an error and search stays
  disabled rather than guessing - unless you pick a machine manually under
  Advanced Search (see below).
- Once detected, a line under the file picker shows the machine, the SPN and
  PN parsed out of the top-level item's own description, the top item
  number, and the remaining description text - e.g.
  "HSG · SPN 016779 · PN 22800 · 7-230-20530-0 · MAIN GRANULATOR HSG PRO
  100L MSN LABORAT".
- The BOM export is expected to have exactly one worksheet; the first sheet
  is always used.

PURCHASED-PART SCOPE
- Only rows whose item number starts with 7-999-, 7-972-, or 1-999- are
  searched - these are the prefixes used for purchased/catalog parts. This
  isn't user-editable (PURCHASE_PREFIXES in index.html).

KEYWORD RULES
- Police Filter: phrase search. The normalized phrase must appear in that
  order.
- Charging AND Valve: both terms must occur in the same description, in any
  order.
- Charging AND Butterfly AND Valve: all three terms must occur.
- AND is case-insensitive.
- Keyword lists are fixed per machine in the file itself (DEFAULTS in
  index.html) - there is no in-browser keyword editor. To change a
  machine's keywords, edit that list in index.html directly.
- A rule that starts with ! (e.g. '!IR and Sensor and Mounting') skips the
  purchased-part prefix check for that keyword only - use this for specific
  items you want found even though their item number isn't 7-999-/7-972-.
  Every other keyword still requires the normal prefix.
- NOT excludes a term: motor NOT air matches any description containing
  "motor" unless it also contains "air". Combine with AND on the positive
  side if needed: Charging AND Valve NOT Butterfly. Multiple NOT terms are
  allowed: motor NOT air NOT electric.
- Under "All Keywords", if a row matches more than one rule, a ! (bypass)
  rule is preferred whenever the row's item number fails the normal
  purchased-part prefix check - otherwise a matching ! rule further down
  the list could be shadowed by an earlier non-! rule that also matches,
  silently dropping the row even though selecting that ! keyword on its
  own would have found it.

DISPLAY LABEL TO SEARCH EXPRESSION
- Use: Display Label => actual search expression
- Spray Pump => peristaltic displays Spray Pump and searches peristaltic.
- Dosing Pump => metering displays Dosing Pump and searches metering.
- The right side can also use AND, for example Charging Valve => Charging AND Valve.

QUANTITY ROLLUP AND ASSEMBLY
- On a multi-level BOM export (rows with a Level/indent column), the Quantity
  column shown is the true total needed for the whole machine, not just the
  count under that part's immediate parent. If the file already has a "Total
  Quantity" column (typical of SAP-style BOM explosions), that value is used
  directly. Otherwise the Level column is used to multiply the part's own
  quantity by every parent's quantity above it.
- An Assembly column shows which top-level system (e.g. Spray System,
  Cleaning System) each matching row belongs to; hover it to see the full
  parent path. Parts like valves and pipes are often reused under several
  different assemblies with different quantities in each place, unlike a
  motor or pump that usually appears once - the Assembly column is how you
  tell those occurrences apart in the results.
- On a flat BOM with no Level column, quantities are shown as-is and the
  Assembly column is blank.

RESULTS TABLE / EXPORT
- The on-screen table only shows Item Number, Description, Assembly,
  Quantity, Level, and Row - Machine, Search Parameter, Search Expression,
  and Sheet are left out of the screen since they're implied by the
  detected machine/context line and don't vary usefully row to row.
- There are no row checkboxes and no CSV download - "Download as Excel"
  writes every current result straight to an .xlsx file, with the full set
  of columns kept for provenance: Machine, Search Parameter, Search
  Expression, Item Number, Description, Assembly, Assembly Path, Quantity,
  Level, Source Sheet, and Source Row.

ADVANCED SEARCH
- Click "Advanced Search" (next to Search BOM / Clear Results) to reveal a
  panel with a Machine override and a keyword editor. It's hidden by
  default - normal use never needs it.
- Machine override: pick GFB / HSG / Mills / Coater manually to replace
  whatever was auto-detected (or wasn't detected at all) for the loaded
  file. This also unlocks Search on a file whose top item number has an
  unrecognized or missing prefix, which is otherwise a hard error - pick a
  machine there and Search becomes available, using that machine's keyword
  list against the loaded file regardless of whether the file "really" is
  that machine.
- Keyword editor: add a new rule (same syntax as everywhere else - phrase,
  AND, NOT, Label => expression, ! bypass) or remove one by clicking the ×
  on its chip. "Reset keywords" restores the current machine's list back to
  what's hardcoded in index.html.
- These edits are session-only: they live in memory for as long as the tab
  stays open and apply to every file you load afterward in that tab, but
  reset the moment the page is reloaded. They never modify index.html, and
  there's no way to save them permanently from the browser - that's by
  design, so a forgotten local override can never silently diverge from
  what's actually shipped in the file.
- One caveat: the context line (machine · SPN · PN · item · type) only
  becomes visible once a search has actually run, since it lives inside the
  Results panel. Overriding the machine before your first search updates it
  internally and enables Search, but you won't see the new context line on
  screen until after you click Search BOM - the status bar message
  ("Machine manually set to ...") is the only immediate on-screen
  confirmation before that.
