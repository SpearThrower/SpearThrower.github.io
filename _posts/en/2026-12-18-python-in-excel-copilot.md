---
title: "Python and Copilot in Excel: Device Limits and the =PY and xl() Formula Workflow"
date: 2026-12-18 18:00:00 +0900
lang: en
translation_key: python-in-excel-copilot
permalink: /en/posts/python-in-excel-copilot/
description: "Run Python analysis in Excel with =PY and Copilot, pass external data through Power Query, and learn each device's limits."
image:
  path: /assets/img/posts/2026-12-18-python-in-excel-copilot-cover.jpg
  alt: "Editorial illustration of a spreadsheet grid, a bar chart, and a cloud inside a dotted container, linked together"
toc: true
pin: false
hidden: true
---

To run Python analysis in Excel, you don't need Python installed on your PC. Type `=PY` in a cell or ask a question in the Copilot chat pane, and the computation runs in an isolated container on Microsoft's cloud, with only the result written back to the sheet. That architecture means formulas stop when the internet connection drops, and Python formulas can error in Excel for iPhone, iPad, and Android. This post starts with the support scope and limits from the official documentation, then lays out a sequence you can follow.

| Item | Manual Excel work | Copilot and Python in Excel |
| --- | --- | --- |
| Repeated aggregation | Copy-pasting formulas | One `=PY` cell |
| Complex statistics | Add-ins and manual work | Built-in analysis libraries |
| Chart building | Formatting item by item | Reproducible in code |
| Data exploration | Filtering by hand | Natural-language questions |
| External data | Import by hand | Power Query integration |
| Work on mobile | Works as usual | Can't edit |

## What it can do

You can use Python's data analysis tools right inside an Excel sheet, and even without knowing code you can ask Copilot to run the same Python analysis. The point is to finish heavy statistics and repetitive data cleanup inside one workbook (a single Excel file) without a separate program.

Python in Excel comes with libraries built in. Five are loaded from the start: pandas (tabular data), NumPy (numeric arrays), Matplotlib and seaborn (charts), and statsmodels (statistical models). Beyond those, you can import libraries such as scikit-learn (machine learning), SciPy (scientific computing), beautifulsoup4 (HTML parsing), and wordcloud as needed. So tasks like "merge several sheets and compute a median by region," "find outliers in a sales trend," or "group customers by similar spending habits" can all run in one cell.

Results come back in two forms. One is an Excel value; the other is a Python object (the result held in Python form, marked with a card icon in the cell). Keeping a DataFrame (pandas' tabular data object) as a Python object makes it easy to carry into the next Python calculation. Flattening the result into ordinary numbers and strings on the sheet, on the other hand, lets you put Excel conditional formatting, functions, and charts right on top of it. A chart drawn with Matplotlib comes back as an image and is placed on the sheet like a picture. Since the computation runs in the cloud rather than on your PC, of course, nothing works offline.

## Step-by-step: how to run it

The process is shorter than you'd think. Have a supported Microsoft 365 subscription and an up-to-date Excel, put your data on the sheet, and run the analysis through a `=PY` cell or Copilot. External files must go through Power Query (Excel's built-in data import and transform tool), though, so it's worth opening that channel from the start.

### Prerequisites: subscription, updates, and an internet connection

This is where most people get stuck first. Python in Excel runs only on a paid Microsoft 365 subscription (consumer, commercial, or education). It is not supported on free consumer accounts, perpetual one-time licenses, device-based licenses, or shared computer activation (SCA) environments where several users share one computer. If you fall into those, the feature won't open at all.

1. Check that your subscription is supported (enterprise and business: Windows Current Channel 2408 or later, Mac 16.96 or later, and Excel for the web; family and personal: preview on the web and Windows Current Channel 2405 or later)
2. Set Excel's update channel to Current Channel and update to the latest build
3. Confirm you're connected to the internet (computations run on Microsoft's cloud, so formulas won't run without a connection)
4. Check that Microsoft 365 Connected Experiences (features that exchange data with Microsoft servers over the internet, like cloud computation) is on
5. In a new blank workbook, open the `Formulas` tab and click `Insert Python`, or type `=PY` in a cell and pick `PY` from the autocomplete list

After typing `=PY`, either pick the autocomplete entry with the down arrow and Tab, or add an opening parenthesis and type `=PY(` to turn the cell into the Python editor. In that state you can type Python code straight into the cell. The cell then shows a PY icon, and the formula bar shows the same icon.

### Reference cell ranges and choose the return type

Inside Python code, there is one gateway to Excel data: the `xl()` function. It can reference ranges, names, tables, images, and Power Query connections, and it takes an optional `headers` argument that says whether the first row is a header. For example, `xl("A1:Z10", headers=True)` treats A1:Z1 as headers and pulls the rest in as tabular data. For a table, it's safer to use the table name together with the whole-range specifier, like `xl("MyTable[#All]", headers=True)`.

1. Put the Python cell in edit mode and select the cell or range to reference with the mouse (the range address is filled into the cell automatically)
2. If needed, toggle between edit and enter mode with `F2` and adjust the address by hand
3. Pick the return type from the Python output menu in the formula bar or `Python output` in the cell's right-click menu (0 for an Excel value, 1 for a Python object)
4. To flatten a DataFrame result onto the sheet, click the `Insert Data` icon next to the cell and pick a value like `arrayPreview`
5. For longer code, expand the formula bar (Ctrl+Shift+U) or open the `Python in Excel code editor` for syntax highlighting and autocomplete

A result returned as a Python object can be previewed by clicking the card icon, which is handy for seeing the shape of a large table. Returned as an Excel value, the result spills directly into cells, so conditional formatting or ordinary Excel functions can be applied right away. One catch: if spilled values meet an occupied cell below, you get a `#SPILL!` error, so leave the spill area empty.

### Bring external data in through Power Query first

Even if you want to use `pandas.read_csv()` or `pandas.read_excel()` in Python code, it won't run in this container. The container blocks network access, external API calls, and local file access completely, so calling those functions immediately raises a `#PYTHON!` error. The standard route is to connect the external data first through Get & Transform (Power Query) on Excel's `Data` tab, then call that connection name with `xl()` in Python.

1. On the `Data` tab, click `Get Data` and choose the source — CSV, database, web service, and so on
2. In the preview window, pick the table, click the arrow next to `Load`, go to `Load To...`, and choose `Only Create Connection` (Python can use it without spilling the table onto a sheet)
3. Note the query name that appears in the `Queries & Connections` pane
4. Type `xl("QueryName")` in a Python cell to pull it in as a DataFrame
5. Click `arrayPreview` on the `Insert Data` icon to lay the processed result onto the sheet

One snag here: this route — importing external data with Power Query and handing it to Python — is not supported in Excel for the web. If you're working in the browser, either build the query in desktop Excel, or pivot to referencing a table already on the sheet with `xl()`.

### Ask Copilot to run the Python analysis

Copilot in Excel uses Python-based analysis to interpret questions too. It finds table-like data in the workbook, computes an answer, and shows you the code block as well when needed. Unstructured data is not supported, though.

1. Click the Copilot icon in Excel to open the chat pane
2. Select the table that holds the data you're asking about, or put the cursor inside its range
3. Type your question in natural language and read the answer (expand the code block to see what it computed, and ask for a summary of the code to check the logic)
4. Continue with a follow-up question under the answer
5. If the result isn't what you want, click the follow-up suggestion `Get deeper results using advanced analysis mode` under the answer, or type `Enter advanced analysis mode` in the chat
6. Edit the Python cells created on a new sheet yourself and refresh when needed (choose `Stop advanced analysis` to end)

Tables and charts in an ordinary chat answer are pasted statically into the sheet, so they don't refresh automatically later. Advanced analysis mode, by contrast, creates editable Python cells on a new sheet, so when the source data changes you can re-run the same code to get fresh results. One condition to remember: Copilot's editing features work only when the calculation option is set to `Automatic`.

## Things to watch out for

The first wall is device and environment, followed by the cloud container's isolation. Opening a workbook with Python formulas on an unsupported device lets you view the workbook, but the moment a Python cell recalculates, an error appears. Excel for iPad, iPhone, and Android is officially on the unsupported list, so while moving around, read only and do edits on desktop or the web.

Formula syntax has stiff limits too. The `=PY` function can't be typed or seen directly in the formula bar; the Python editor creates it and puts it in the cell. It can't be combined with other Excel functions, so nesting a Python formula inside `IF` or `SUM` won't even be accepted. The Python code and return type as function arguments must also be fixed values. You can read a cell's Python formula with the `FORMULATEXT` function, and add-ins can read and write that function.

Here are the errors you'll run into most. Because computation happens in the cloud, a slow result shows `#BUSY!`, and after 60 seconds you have to reset the connection by clicking `Reset Runtime` in the `Python Group` on the `Formulas` tab or pressing Ctrl+Alt+Shift+F9. `#CONNECT!` clears the same way. If a run exceeds its time and shows `#TIMEOUT!`, raise the Python formula time limit in `File > Options > Advanced` under the "When calculating this workbook" section. A Python formula that references a constantly changing cell like `RAND` produces `#CALC!`, and so does data over 100 MB in one go. `#PYTHON!` is most likely a syntax error; the diagnostic pane that opens automatically shows stdout and the error message, so the cause is usually obvious fast.

On security: your data is not stored in the cloud. The container lives while the workbook is open or until it hits a time limit, then is discarded, and no data persists between sessions or users. Python code can't access your computer or account, and it can't touch the network or user tokens. Data isn't shared with third parties and isn't used for Copilot AI training. Do remember that Copilot's answers and code can be wrong, so review the calculation before trusting a number, and when Copilot edits the workbook directly, saved changes are visible to co-authors too — keep in mind that version history can undo them.

## Q&A

<style>
  .qa-box {
    margin: 1.5rem 0 2rem;
    display: flex;
    flex-direction: column;
    gap: 0.75rem;
  }
  .qa-item {
    border: 1px solid var(--border-color, #e5e7eb);
    border-radius: 10px;
    background: var(--card-bg, rgba(128, 128, 128, 0.04));
    overflow: hidden;
    transition: border-color 0.2s ease, box-shadow 0.2s ease;
  }
  .qa-item[open] {
    border-color: var(--link-color, #2a7ae2);
    box-shadow: 0 2px 10px rgba(0, 0, 0, 0.05);
  }
  .qa-q {
    list-style: none;
    cursor: pointer;
    padding: 1rem 1.15rem;
    display: flex;
    align-items: center;
    gap: 0.7rem;
    font-weight: 600;
    color: var(--heading-color, inherit);
    line-height: 1.45;
  }
  .qa-q::-webkit-details-marker {
    display: none;
  }
  .qa-badge {
    flex-shrink: 0;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    width: 1.55rem;
    height: 1.55rem;
    border-radius: 6px;
    background: var(--link-color, #2a7ae2);
    color: #fff;
    font-size: 0.8rem;
    font-weight: 700;
  }
  .qa-q-text {
    flex: 1;
  }
  .qa-q::after {
    content: "+";
    flex-shrink: 0;
    font-size: 1.15rem;
    font-weight: 500;
    color: var(--text-muted-color, #888);
    transition: transform 0.2s ease;
  }
  .qa-item[open] .qa-q::after {
    content: "−";
  }
  .qa-a {
    padding: 0.9rem 1.15rem 1.1rem 3.4rem;
    border-top: 1px solid var(--border-color, #e5e7eb);
    color: var(--text-color, inherit);
    font-size: 0.96rem;
    line-height: 1.7;
  }
  .qa-a p:last-child {
    margin-bottom: 0;
  }
</style>
<div class="qa-box">
  <details class="qa-item" open>
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">What's the difference between standard and premium calculation, and why can't I select manual or partial recalculation mode?</span></summary>
    <div class="qa-a"><p>Paid Microsoft 365 subscribers get standard calculation and automatic recalculation by default, plus faster premium calculation up to a set monthly limit. Once you use up that limit, you drop to standard for the rest of the month, and it resets at the start of the next month. If calculation feels slow, first check whether a message like <code>Limit Exceeded: You're using standard Python in Excel calculation speeds.</code> appeared.</p><p>Using manual or partial recalculation requires a separate Python in Excel add-on license. If you pick manual or partial mode without the add-on, you get <code>#BLOCKED!</code> with a message that the calculation mode isn't supported. If you bought the add-on and use it on several computers, the license can take 24–72 hours to apply; then click <code>File &gt; Account &gt; Update License</code> to refresh it yourself.</p><p>In manual or partial mode, automatic recalculation stops, which speeds things up while you build, but cells with stale values get a strikethrough. You then recalculate yourself with one of: F9, <code>Formulas &gt; Calculate Now</code>, or <code>Calculate Now</code> on the error icon next to a stale cell.</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">Python formulas won't run in a file downloaded from the internet, or I see #BLOCKED! — what do I do?</span></summary>
    <div class="qa-a"><p>Workbooks downloaded from the internet or an untrusted source follow the same security policy as any other Excel file. Python formulas don't run in Protected View (the safe screen that blocks editing when a file opens), and they don't run by default in a workbook opened with Microsoft Defender Application Guard either. First move the file to a trusted location, allow editing, and reopen it.</p><p><code>#BLOCKED!</code> has several causes. If Microsoft 365 Connected Experiences is off, allow it in privacy settings; the same error appears when license or version requirements aren't met or when you're signed in with an unsupported account type. When compute resources were recycled or you exceeded a connection limit, clear it with <code>Formulas &gt; Reset Runtime</code>; if you see <code>Python functions disabled</code>, click <code>Enable Content</code> on the ribbon or ask your administrator.</p><p>To turn the security warnings themselves into a policy, adjust the <code>PythonFunctionWarnings</code> value under <code>HKCU\software\policies\microsoft\office\16.0\excel\security</code> from an administrator Command Prompt. A value of 0 is the default that turns all security warnings off, 1 shows a warning bar when opening a file with Python formulas, and 2 blocks all Python functions in the workbook and returns <code>#BLOCKED!</code>. For example, run <code>reg add HKCU\software\policies\microsoft\office\16.0\excel\security /v PythonFunctionWarnings /t REG_DWORD /d 1 /f</code>.</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">I scattered Python cells across several sheets and now it can't find a variable — how should I set up calculation order and initialization?</span></summary>
    <div class="qa-a"><p>Python in Excel calculates row by row. It sweeps a row from column A to column XFD, left to right, then moves down to the next row. This order also follows sheet order in the workbook, so a sheet holding the data and variables for the analysis must come before the sheet that calculates from them. If the cell defining a variable sits after the cell referencing it, the name can't be found and you get an error.</p><p>That's why the official docs suggest putting import statements and other settings together on the workbook's first worksheet. You can even keep the first sheet blank and dedicated to initialization. Library imports can be managed not only by writing them in a cell but also in the pane opened by <code>Formulas &gt; Initialization</code>, which works like <code>init.py</code> in a local Python project and applies separately to each workbook.</p><p>This pane comes with statements importing NumPy, pandas, Matplotlib, statsmodels, and seaborn, along with <code>import excel</code>, <code>import warnings</code>, <code>warnings.simplefilter('ignore')</code>, <code>excel.set_xl_scalar_conversion(...)</code>, and <code>excel.set_xl_array_conversion(...)</code>. You can edit or delete the library imports, but leaving the latter five statements alone is safer since removing them can break calculations. Remember that changing initialization settings affects Python analysis in Copilot in Excel the same way.</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">Can Python formulas replace existing VBA macros or pivot tables, or work alongside them?</span></summary>
    <div class="qa-a"><p>Short answer: not replace — only coexist. Python functions can't return objects like macros, VBA code, or other formulas, and Python code can't reach formulas, charts, pivot tables, macros, or VBA properties in the workbook. The only things it can read and write are cell values designated with <code>xl()</code> and data arriving through Power Query connections. Macro automation like 'press a button to build a report and save the file' has to stay in VBA.</p><p>Likewise, Python cells can't create pivot tables or change their fields directly. If you return a Python result as Excel values and spill it onto the sheet, though, you can use that range as the source for a pivot table or Excel chart. The reverse also works: point a range at existing pivot table result cells and read them with <code>xl()</code>. In practice, split the roles — Python cells for aggregation and analysis, VBA and pivots for automation triggers and report structure.</p></div>
  </details>
</div>
