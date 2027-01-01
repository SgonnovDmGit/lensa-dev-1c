# What's new

## 0.71.0 — 31.12.2026

- **The cause of an error while debugging.** The agent reads the error text, the call stack and the variable values where the program stopped. The «Trust» mode is required.
- **Constants and the whole extension.** The agent reads a constant with its type and saves the whole extension even when none of its modules is open.
- **Copying your own messages.** The «Copy» button is now on your messages too.
- **The balance when the subscription is used up.** The header shows how many coins are left and when the subscription renews.
- Fixed the bugs that were found.

## 0.70.1 — 31.12.2026

- **The connection drops, the work goes on.** The agent repeats the request itself and continues from the same place.
- **Changes work in 1C:Enterprise at once.** Updating the database is the last step of the agent's plan: agree to the plan, and the agent does it.
- Fixed the bugs that were found.

## 0.70.0 — 29.12.2026

- **Attribute types at once.** Ask about a catalog, a document or a register: the agent sees the types of the fields, not only their names. On a large infobase the first answer may take 10–15 seconds longer.
- **Extension objects as a whole.** The agent reads the attributes, tabular sections and forms of an extension's object, including one it has just created.
- Fixed the bugs that were found.

## 0.69.0 — 28.12.2026

- **Debugging from the chat.** Ask the agent to find an error with the debugger: it sets a breakpoint, starts debugging, steps through the code and says where the program stopped. The «Trust» mode is required.
- **New objects without a subsystem.** The agent saves the configuration even when 1C warns that an object is not in any subsystem, and names that object.
- **Updating the database and the mobile client.** If 1C warns that the mobile client will stop working, the agent asks you on a card and remembers your consent for that infobase. You can reset it in «Settings → AI settings».
- Fixed the bugs that were found.

## 0.68.0 — 28.12.2026

- **The whole configuration in a few seconds.** Ask what catalogs, reports or enumerations there are: the agent sees objects of every kind and finds them by name and by synonym. The Designer windows do not move. The switch is «Settings → AI settings → Read the configuration structure quickly».
- **An object as a whole.** The agent reads all attributes, forms and templates of an object, not only the visible part of a list.
- **New attribute types.** The agent can set «Any reference», a reference to any catalog or document, a defined type and a characteristic.
- Fixed the bugs that were found.

## 0.67.0 — 28.12.2026

- **Removing an extension.** Ask the agent to delete an extension: it asks you to confirm on a card and deletes it itself. The «Trust» mode is required.
- **Development skills.** The agent writes code in extensions and external data processors with more confidence: plan, edit, module check.
- Fixed the bugs that were found.

## 0.66.0 — 26.12.2026

- **The price of a long request.** Point at a model in the list: if a long request to it costs more, the hint says from what size and how many times more.
- **Reading constants.** The agent reads the type, synonym and comment of a constant — in the configuration and in an extension.
- Fixed the bugs that were found.

## 0.65.2 — 22.12.2026

- Fixed the bugs that were found.

## 0.65.1 — 21.12.2026

- Fixed the bugs that were found.

## 0.65.0 — 20.12.2026

- **Context compaction is visible.** While compaction runs, the chat shows its own line with a timer. A finished compaction is a one-line card: how much was compacted and by what percentage; a click opens the full summary, earlier messages can be shown.
- **A development task follows a plan.** The agent saves a spec, proposes the steps and asks «Shall we do it this way?» once; a simple change is made at once.
- Fixed the bugs that were found.

## 0.64.0 — 17.12.2026

- **Registers.** The agent finds information and accumulation registers by mask and reads their composition — dimensions, resources and attributes, register kind, periodicity and write mode — and any field with its type, composite ones included. Extension registers too.
- **Constants.** The agent creates a constant of the needed type in the configuration or in an extension.
- **Large modules in pages.** The procedure map of a huge module opens 100 procedures at a time and can be filtered by part of a name.
- **Launching 1C:Enterprise.** The agent launches Enterprise for the base it works with and says what 1C showed: the main window, sign-in, a warning or a message.
- Fixed the bugs that were found.

## 0.63.1 — 16.12.2026

- Fixed the bugs that were found.

## 0.63.0 — 16.12.2026

- **Agent memory.** Settings get a «Memory» tab: the agent can remember what matters about you and your bases across dialogs. There you also pick the notes language, see the profile and open «My notes», where any note or the whole memory can be erased. The tab appears once the server enables memory for Developer.
- **Window zoom.** Ctrl+mouse wheel, Ctrl+plus and Ctrl+minus zoom the main window, help and the update window from 80 to 200 %, Ctrl+0 returns to 100 %. Each window keeps its own zoom.
- **Mask search finishes sooner.** The tree walk stops once every section that can hold a match has been passed.
- **Hover is visible.** «Send» and the mode button under the input react to the mouse.
- Fixed the bugs that were found.

## 0.62.0 — 15.12.2026

- **You see how the search goes.** While the AI looks for objects by part of a name, the tool card shows which section it walks and how many it has found. The first search answers in full and faster.
- **Creating an extension can be cancelled.** «Stop» before the creation is confirmed cancels it and closes the 1C window; after the confirmation the creation is finished.
- **The AI borrows what it needs.** When an attribute in an extension needs an object of the main configuration, the AI borrows it and tries again, and it states the reason of a refusal as 1C gave it.
- **Windows are named at once.** A module the AI opened shows up in the window list with its name right away, and it opens faster.
- **Large monitors and 150–200 % scale.** Attributes, borrowing, code writes and new extensions work in a configurator with a large scale and a narrow tree pane, and code writes also work when a remote desktop holds the clipboard.
- Fixed the bugs that were found.

## 0.61.0 — 14.12.2026

- **The AI keeps the window it opened.** After opening a module, the AI reads and edits it right away, even when the configurator is minimized.
- **Less spent on large modules.** A module over 1000 lines reaches the AI as a map of procedures, and it reads only the procedures it needs — the context is not filled with the whole module.
- **One button while the AI answers.** Empty field — «■» to stop; text typed — «↑» to add it to the current turn. Esc in the field stops the answer too.
- **If the AI goes quiet.** When the AI ends a turn without an answer, the feed shows «The model stopped without an answer.» with a «Continue» button.
- **Extensions are created more reliably.** Creating an extension no longer fails when it comes right after another configurator operation.
- **The turn caption is readable.** The text on the amber turn chip is noticeably darker.
- Fixed the bugs that were found.

## 0.60.0 — 10.12.2026

- **An extension for the whole task.** Ask, for example, to block posting a sale when the customer has an overdue debt — the AI creates an extension, borrows the document, writes and checks the handler, saves the extension and updates the infobase. The new extension works in 1C:Enterprise right away: the AI clears its «Safe mode» and «Dangerous action protection».
- **The main form in an extension.** The AI sees which form of an extension is the main one and, after creating a form, says whether it became the main one.
- **The configurator has just opened — the AI already works.** If the configuration is not open in the configurator yet, the AI opens it itself. A one-letter search on a large configuration answers honestly: what it found and whether it went through everything.
- **Update with one consent.** Agree to download and install — the program downloads, installs and restarts by itself. The update window is the same size as «What's new» and can be resized.
- **Usage history without noise.** Automatic dialog titles no longer show up in the usage history.

## 0.59.0 — 09.12.2026

- **Extensions work like the main configuration.** The AI creates forms in an extension, opens and edits an extension's common modules and data processors, reads the tabular sections of borrowed objects and finds an extension's objects by part of the name.
- **A clear answer when an extension is not applied.** If 1C cannot apply an extension after the database update, the AI closes its window and says which extension and why; the list stays in the "Check of applicability" panel.

## 0.58.0 — 09.12.2026

- **The AI creates forms.** Ask for an item, list or choice form of a catalog or a document, or a data processor form, and the AI adds it through the form wizard under the name you want. It becomes the main form only if you ask for that. If a form with that name exists, the AI says so and creates nothing.
- **Form modules within reach.** The AI finds and edits a form's module even when several forms are open in the Designer.

## 0.57.0 — 08.12.2026

- **A "Problems" panel under the code.** Errors, warnings and notes are counted separately, errors come first and in red. Rows can be selected and copied, and a click takes you to the place in the code. Parse errors are short: "A statement is expected", "EndProcedure is expected". The panel opens by its arrow or by "Check locally".
- **Checking does not get in your way.** While you type, an unfinished line is not underlined: the check runs after 30 seconds without keystrokes, or at once on "Check locally".
- **Less noise from the checker.** Spelling and style notes are off by default — turn them on in the new settings tab "Syntax check".
- **The AI formats the sandbox** with the same rules as the "Format" button — the whole module or selected lines.
- **Formatting marks** — a checkbox in the "Editor" settings tab: spaces, tabs and characters that should be replaced become visible.

## 0.56.0 — 07.12.2026

- **A minimized Designer no longer gets in the way.** The AI restores it without taking your focus and minimizes it again afterwards. If it cannot restore it, the AI tells you why.
- **New catalogs and documents.** Ask the AI to create a catalog or a document and it adds the object to the configuration under that name; if one with that name exists, it says so and creates nothing.
- **Configuration repository.** The AI shows which objects are locked and by whom, locks an object, commits changes with a comment and updates the configuration from the repository. It never types the repository password: if 1C asks you to sign in, do it in the Designer. To learn who locked an object, the Designer may appear on screen for a couple of seconds.
- **The AI waits for long operations.** When a 1C operation runs longer than 5 minutes, the AI can wait for its result instead of starting over.
- **Composite types in full.** The AI sees every type a composite attribute consists of.

## 0.55.0 — 03.12.2026

- **Long 1C operations no longer break off.** When the Designer is busy or hangs, the operation waits for it instead of giving up on a clock. After 5 minutes the AI learns it is still running and it finishes in the background; its card shows how long it has run and whether 1C responds.
- **Creating an extension leaves no dialog behind.** A left-over "New configuration extension" dialog is closed; one you have typed into is left alone.
- **Sandbox editor.** "Fold all" and "Unfold all", an "Editor" settings tab; "Format" wraps long lines and puts one statement per line; an unclosed quote no longer colours the code below.
- **BSL LS is on from the start** and installs itself; the dialog picker opens without a freeze.

## 0.54.0 — 02.12.2026

- **Reference and composite types.** Ask the AI to add an attribute that refers to a catalog, document, enumeration or another object, or one of a composite type — say "string 25, number 10.2 or a reference to Counterparties". It works for object attributes, tabular-section attributes and in a borrowed object of an extension. The AI checks that 1C wrote exactly that type.
- **Tabular sections are read more precisely.** Reading a tabular section right after adding its attribute no longer breaks off, and an object's structure no longer lists the attributes of an expanded tabular section as sections of their own.

## 0.53.0 — 02.12.2026

- **A clearer dark editor.** Fold arrows and line numbers are visible on the dark background, `#Область` regions are orange, names are bright white, quoted text is yellow. Procedure and function names and their calls get their own colour in every theme: bright bold turquoise in the dark one, bold blue in the light and 1C ones.
- **Sandbox ↔ project files.** The new ⇲ button next to the transfer buttons saves the sandbox text into the base's PROJECT FILES: type a name and press Enter. If a file with that name exists, you choose to replace it or save a copy. Back the other way: the "to sandbox" button in the file view puts the file text into the sandbox of its base.
- **Live dialog picker.** The dialog name field and its ▾ light up with the accent colour under the mouse, the dialog list highlights the row under the cursor, and the items of the "+ ▾" menu light up too.
- **Lines and borders.** The left panel is set off with lines like the chat. The borders of the task board, the left panel and the code column light up under the mouse and darken while you drag them.

## 0.52.0 — 01.12.2026

- **Tabular sections.** Ask the AI to create a tabular section of a catalog or document and to add attributes to it — string, number, date or boolean. It works in a borrowed object of an extension too. The AI saves only when you ask.
- **Launch a base by its path.** The AI sees the bases from the 1C list and from the panel together with their paths and starts the Designer by path — of a file base or a server one, even if it is not in the 1C list.
- **Lines around the chat.** Thin lines set off the dialog header, the input box and the board edge; the board slides out right from the header. The "✎" and "+" buttons in the header stand out more and light up on hover, like the sandbox buttons.
- **Reading on a new base.** The AI now reads objects also in the Designer of a new base whose windows have the default layout: such reads used to break off.

## 0.51.0 — 30.11.2026

- **The task board is a plan with steps.** A task opens into steps 1.1, 1.2…, a branch collapses, and the task status is derived from its steps. The AI splits the work into a task and its steps itself.
- **The board slides out on the right.** The "☰ Task board" button under the dialog header opens and closes it; while it is open, the button is filled and shows ✕. Drag its edge to resize it up to half the window; the chat never gets narrower than 480 px. Esc closes the board.
- **Rows like in the Assistant.** Rename right in the row; move tasks and steps from the ⠿ menu, which also holds the description and the tracker number. Tooltips show after a second and a half, not at once.
- **Launch a base that is not in the list.** "▶ Launch a base…" under the base list: bases from the 1C list that are missing from the panel, or a base folder.
- **Sign in to a base once.** Right-click a base → "Base sign-in…": the user name and password are kept on your machine and passed when the Designer starts; the AI never sees them. After saving, the base starts at once, and the list shows "🔑 user" under it.
- **The editor loads in the theme colour.** No white flash; our logo spins while it loads.

## 0.50.0 — 28.11.2026

- **Search by part of a name.** Don't remember the exact name? Ask the AI to find objects whose name contains a word: it gets a list with the class and synonym. Your own text in the Designer tree's search field is put back afterwards.
- **Common modules and data processors.** The AI opens a common module, a data processor's object module and forms, and reads its attributes and forms.
- **Launch the Designer from the base list.** Right-click a closed base → "Launch Designer".
- **Sandbox toolbar as icons.** The buttons above the editor are now icons in one line with their names in tooltips; the move icon "⇤" comes first and points to the base list; its tooltip names the base and its path. A new "Paste" button puts the clipboard text at the cursor. The chat code button is now "← to sandbox". "Copy" shows a check mark.
- **A base sandbox sees its windows.** The base sandbox chat again reads and edits that base's Designer windows.
- **Extension objects.** Attributes of an extension's own document are read also when several extensions are open; when an object is not in the main configuration, the AI learns which extensions are open.

## 0.49.0 — 26.11.2026

- **A sandbox for every base.** The selected base's block starts with "Sandbox" and its line count. Each base keeps its own sandbox code and dialogs, also after the Designer restarts. The common sandbox stays at the top of the sidebar.
- **Move code into the right base.** From a base sandbox, "→ to <base>" puts the code into the active Designer window of that base. If the Designer is closed, the button tells you to open it.
- **The common sandbox asks where.** "→ to base ▾" lists the open bases — pick the one to move the code into.

## 0.48.0 — 26.11.2026

- **Add to a running answer.** The input box works while the AI answers: "↑" sends a follow-up into the current turn, "■" stops it. The follow-up waits "queued" — you can cancel it — and goes out as soon as the AI finishes its Designer action. If it misses the turn, it stays as a "next turn" line above the input box.
- **A new model picker.** A table: model, input and output price per 1M tokens, cache prices under them. The reasoning scale with labels follows the model. If a model leaves the catalog, a model of the same family is picked.
- **Project files.** The sidebar block is now "PROJECT FILES", the folder is "Documents\Линза Разработчик 1С\Project_files"; existing files moved on their own. Add files with "+" or drag them from Explorer, delete them with a right-click on the row. A file from an AI answer goes to the project with "⇲ to project".
- **Several queries in one file.** When a `.q1cs` file holds several queries, their list sits above the text — pick the one you need.
- **A wider sidebar.** Drag the sidebar edge with the mouse; a double-click restores the usual width.
- **Restructuring without asking.** In "Settings → AI settings" you can let the AI update the infobase without the restructuring window. Off by default.
- **Code in the dark theme** uses the query colours: keywords red, names yellow.

## 0.47.0 — 25.11.2026

- **An AI folder for each base.** Each Designer base gets its own folder in Documents — "Линза Разработчик 1С\Файлы ИИ". It stays after the Designer restarts. The sidebar shows an "AI FILES" block with subfolders under the open modules; its icon opens the folder in Explorer.
- **View a file in the app.** Click a file to see it highlighted in the code column.
- **A query in a file for the Query Console.** A `.q1cs` file opens as the query text with query highlighting and an info line: name, parameters, where it came from. The "File XML" switch shows the file as it is; a button copies the query text.
- **The failure reason stays.** The card of a failed action keeps its reason line after the conversation reloads.

## 0.46.1 — 24.11.2026

- **Several Designer actions at once.** When the AI asks the Designer to find a catalog and a document at the same time, the second action waits for the first instead of failing with "Designer is busy".
- **The Designer window list on platform 8.3.27** no longer fails as a whole when a Designer window changes while it is read.
- **Reasoning in its place.** When the AI thinks, searches the help, thinks again and searches again, both "Reasoning" blocks show during the answer — the same as after reloading the conversation.

## 0.46.0 — 23.11.2026

- **See what the AI is doing.** While a turn runs, a line under the answer shows the model name, the stage ("Thinking", "Analyzing", "Working in Designer") and a turn timer. A search in the 1C help or on the web shows in the answer at once, not with the finished answer.
- **Manager module and tabular sections.** Ask "open the manager module of the Номенклатура catalog" or "which attributes does the Товары tabular section of the customer order have" — the AI opens the module and lists the attributes. In an extension it reads the properties of one attribute: name, type, synonym.
- **The Designer on request.** Say "open the Designer of the Бухгалтерия infobase" — the AI finds the infobase in the 1C list, starts the Designer and continues working in it.
- **The AI knows which module you have open** — even when 1C does not report the cursor line.
- **Typical questions during an answer.** The typical questions button works while the AI is answering: the question goes into the input box, and you send it yourself.
- **Fixed.** The form module opens at 125 % display scale. If the infobase has no objects of the requested kind, the AI says so instead of answering "Operation aborted".

## 0.45.0 — 20.11.2026

- **An attribute and its filling in an extension.** Ask "add a posting date attribute to the customer order in the extension and fill it on posting" — the AI borrows the document into the extension, adds the attribute, writes a before-write handler in the extension's object module, checks the module and saves the extension.
- **It waits instead of giving up.** While the Designer is busy (opening a big configuration, building the tree), the AI waits for it instead of cutting the action off on a timer. A closed configuration is opened by the program itself.
- **An honest "no such object".** If an object does not exist, the AI says so and offers similar names ("Similar: ЗаказКлиента, ЗаказНаСборку…"); if the object is not borrowed into the extension, it says that too. After such an answer the Designer is free for the next actions.
- **Fixed.** Creating an extension on a big configuration. Adding an attribute to an object with a long attribute list. Working again with an object that is already open. The object module opens even when the tree command did not work.
- **Not yet.** Reading the properties of one attribute in an extension (name, type) — in the next version.

## 0.44.1 — 20.11.2026

- **Fixed.** The program no longer closes after an AI answer that has inline code. If the program does crash, the cause is kept in a file in `%LOCALAPPDATA%\LenSaDev1C\logs` (its name starts with `crash-`) — send it to us.

## 0.44.0 — 19.11.2026

- **Object forms.** Ask "open the item form of Номенклатура" or "open its form module" — the AI opens the form in the Designer and switches it to its module. It sees which forms an object has and which of them is the main one.
- **Forms in extensions.** The AI borrows a form into an extension, opens and edits the extension's form module and loads it back.
- **Fixed.** Reading an object whose editor is already open no longer fails. Adding an attribute no longer leaves an empty "Реквизит1" row and works with an extension tree open alongside. Loading an extension from files runs to the end.
- **Not yet.** Adding an attribute to an object with a long attribute list (when the list does not fit in the tree window) is not reliable yet: the AI reports that the outcome is unknown — check the object in the Designer.

## 0.43.0 — 18.11.2026

- **Answers appear as they are generated.** Text fades in while the AI writes it — also when it is working in the Designer. While you are at the bottom of the dialog, the feed follows the answer. If the connection drops, the app finishes reading the answer by itself; "Stop" keeps the text already shown.
- **Long turns are not cut off.** An AI step after work in the Designer is no longer limited to five and a half minutes, and context compaction waits for the server in the background.
- **Objects with common names.** In a large configuration the AI finds an object even when attributes of other objects carry its name — for example, "Номенклатура" or "ЗаказКлиента".
- **Fixed.** After a failed read the AI no longer restores its own tree search text as yours.

## 0.42.0 — 16.11.2026

- **The AI adds an attribute.** Ask "add a Branch code attribute, string 20, to the Warehouses catalog" — the AI creates an attribute of a simple type (string, number, date, boolean) in the Designer and checks which type it got. If something goes wrong, it removes the unfinished attribute.
- **Saving and applying to the infobase.** When you ask, the AI saves the configuration and applies the changes to the infobase. It warns about someone else's unsaved edits, and if the restructuring touches more than its own additions, it applies nothing and shows the list of changes.
- **An extension's purpose.** The AI changes an extension's purpose — adaptation, patch or add-on — and names the result.
- **Search in 1C help and on the web.** The AI looks for answers in the 1C:Enterprise 8 language help and on the web; the dialog shows what it is searching for and the list of sources.
- **Links in answers.** Links to sources are clickable and open in the browser.
- **Fixed.** The Designer window list no longer fails after two modules are opened. On a configuration with a synonym the AI finds objects in the tree.

## 0.41.0 — 15.11.2026

- **Files from the AI.** Finished files of an answer are listed at its end: "↓" saves a file, and once saved it can be opened or shown in its folder. The app checks the file against the server before writing it to disk.
- **Your file with a question.** The "+" button, drag and drop or Ctrl+V: text and 1C code, PDF, Word, Excel, PNG and JPEG images. Tiles show what has been uploaded and, if the chosen model cannot read a file, why — before you send.
- **Sent files in the dialog.** Above your message are tiles of its files with image thumbnails; an image opens in its own window.
- **The task board no longer answers for you.** Ticking the "Accepted" column does not start a turn by itself — the ticks go with your next message.
- **A clear start of the update download.** While the server prepares the file, the window says "Preparing download…" instead of sitting at 0%.
- **Scrollbars match the theme.** In the dark theme the scrollbar is dark and thin.
- **Fixed.** The AI no longer calls a module with code empty in the 8.3 Designer. If the "1C extensions" window does not close, the reason is shown and closing the app again works.

## 0.40.0 — 13.11.2026

- **The AI sees the infobase's extensions.** Asked "which extensions are there?", it lists them with their purpose and marks the disabled ones — no need to give it a name any more.
- **Extension properties.** The AI reads the synonym, name prefix, purpose and the "Active" flag, and says plainly where a value is empty and where it could not be read.
- **Long lists in full.** An object with a hundred attributes or more is read page by page and listed completely, not cut off at the hundredth.
- **A disabled extension stands out.** When opening a module in an extension with "Active" cleared, the AI warns that the infobase does not apply its code.
- **Your tree search stays.** If the configuration tree search field held your text, it comes back after the AI's turn with the same filter; the AI clears its own search after itself.
- **The header at startup.** "Connected" appears at once and the "Update to …" button a second after connecting; in the dark theme its text is white.

## 0.39.0 — 12.11.2026

- **Answer cost from the server.** The "i" card and its tooltip show the cost of the whole answer as the server counted it, including tool continuations. An answer covered by a subscription says "By subscription"; a mixed one shows the subscription and the extra coins.
- **Subscription in the header.** The subscription name, linking to your account, and what is left of the daily and weekly quota; coins next to it if "Always show coins" is on. With free coins only there is a "Top up" button. When coins run short you see how many you have and how many are needed, and a reminder comes when only a few answers' worth is left.
- **Question presets.** A cloud button in the input field opens ready-made questions; the chosen one goes into your draft, and you send it.
- **See what the server is doing.** During an answer the chat shows lines for server tools — for example, which skill the AI has loaded.
- **"Interrupt" no longer breaks the dialog.** Interrupting while a tool is running cancels the turn on the server too, and the next message is answered as usual. While the previous turn is finishing, the app waits for it instead of showing an error.
- **"What's new" from the server.** Help shows the notes of every release from the server, and the built-in ones offline. With the English interface the update window shows the English text.
- **Installer in Russian.** The app is called «Линза Разработчик 1С» in the setup wizard, in Apps, in the Start menu and on the shortcut; the publisher is «Лаборатория цифровой механики»; the wizard has its own pictures.

## 0.38.0 — 10.11.2026

- **Extension purpose.** A new extension can get a purpose — «Исправление» (correction), «Адаптация» (adaptation) or «Дополнение» (addition), as 1C names them — in the "1C extensions" window or by asking the AI. The AI names the purpose it read back from the Designer. If an extension with that name already exists with another purpose, it creates nothing and explains why.
- **More reliable borrowing from the chat.** An object is borrowed into exactly the extension you named, and a successful borrow no longer looks like an error.
- **Disabled extensions.** An extension with "Active" cleared can be borrowed into and edited like any other.
- **The tree on 1C 8.3.27.** Searching the configuration tree and objects at the edge of the list no longer break the AI's work.
- **Clearer chat cards.** Extension commands show a title in the interface language instead of an internal name, with no technical text.

## 0.37.0 — 06.11.2026

- **Installer.** You can now install the app from an MSI file: for yourself without administrator rights, or for all users of the computer, for example on a terminal server. A shortcut appears in the Start menu. The ZIP without installation is still available.
- **Updates from the app.** When a new version comes out, an "Update to …" button appears in the title bar. The app downloads the update, checks the file, installs it and restarts — your dialogs and settings are kept.
- **Update tab.** The settings show the version and how the app is installed; you can check for an update manually and read what is new in the next version.
- **Copyable settings texts.** Messages and statuses in the settings can be selected with the mouse and copied.

## 0.36.0 — 05.11.2026

- **Edit extensions from the chat.** The AI opens an extension module, edits it, checks it with the platform and saves it. A save is confirmed only by 1C's answer; a module with errors is not saved, and you see the error text.
- **Shorter way to an object.** An object visible in the tree is used right away, without a search. "Save" and borrowing no longer make extra checks or wait for nothing.
- **The Designer stays out of the way.** A minimized Designer is minimized again after an operation. A closed main configuration is opened by the operation itself, and a failed read no longer leaves the Designer "busy".
- **Writing code on 1C 8.3.27.** Editing a module on this platform version no longer breaks the work. If the pasted text does not match the expected one, the edit is rolled back automatically and your clipboard is restored.
- **All attributes.** The attribute list is read in full, not only its visible rows. An attribute of an open but covered object can be read too.
- **More reliable with extensions.** Borrowing into an extension that already has many objects is confirmed correctly. An extension tree left over from a previous Designer session no longer breaks reading.
- **Clear chat cards.** A tool card shows a short note about what happened, without instructions for the AI. Right-click to copy its text.

## 0.35.0 — 04.11.2026

- **Proxy.** On the Key tab of the settings you can use the Windows system proxy, connect directly, or set your own proxy with a login and password. It applies immediately, without a restart; "Check" names a clear reason when there is no connection.
- **Tabbed settings.** Key, Billing, AI settings, Markers, General, About and Feedback are listed on the left, as in the Assistant.
- **Billing.** Balance, subscription and its end date, daily and weekly remainders, the key's share and the corporate key mark, with top-up and pricing links — all in one place.
- **No sign-in window.** The app opens the main window right away; without a key the settings open on top of it, so you can set up a proxy before entering the key.
- **Themed dialog title bars.** In the dark theme dialogs no longer open with a white title bar on Windows 10, Windows Server or over Remote Desktop.
- **Clearer refusals.** A deactivated account or organization, a model not on your plan, and a request rejected by the content policy each get their own message. Models outside your plan are shown locked in the list and are never picked automatically.

## 0.34.1 — 04.11.2026

- **Maintenance release.** A new delivery of the accepted 0.34.0 improvements, without changing configurator behavior.

## 0.34.0 — 04.11.2026

- **Fewer unnecessary navigation steps.** Reading reuses the correct open module instead of always reopening the extension and finding the object from the root.
- **Read without switching to the editor.** An available open module can be read without forcing it active.
- **More precise source selection.** Improved reuse of known base-configuration and extension windows, including objects with matching names.
- **Borrow from the open configuration.** No preliminary switch to the extension is required; source tabs in a shared pane are supported.
- **No unnecessary short search limit.** Search reset is confirmed from the actual tree within the overall operation budget. An unconfirmed search is not reported as a missing object.

## 0.33.0 — 29.10.2026

- **Cache in the usage history.** The hourly history now shows cache-read and cache-write columns per model — see how caching shapes the cost. Values appear after the server update; until then the cells show a dash.
- **Cleaner check cards.** A module check without a bound object no longer shows the technical “Module” subtitle — just the title and the check result.
- **Readable dark theme.** Accent action buttons (Save, send) now use white letters on the rose fill.

## 0.32.0 — 29.10.2026

- **Working with an extension.** This workflow is currently manual in the dedicated “1C extensions” window; the AI does not yet manage extensions directly. The buttons let you create an extension, adopt an object, read its module, prepare a change, check it with the platform and explicitly save. The window shows which extension owns the code.
- **A local draft.** Edit a module as text or in exported files. Your draft is saved separately; a conflict with live 1C code stops application and preserves your edits.
- **Background actions in Designer 8.5.** Reading, sending code, platform checks and extension commands run without switching to the 1C window. An uncertain outcome is reported separately and is never retried automatically.
- **Additional BSL checks.** An optional component checks code and coding standards in the sandbox and local module. Settings let you install it, inspect its state and remove it. Platform checks remain available separately.
- **The actual open window.** The active module follows the current 1C state; an unknown name is explicitly marked in the window list.

Extension commands for the AI will become available after the server update.

## 0.31.0 — 25.10.2026

- **Hourly usage history.** Settings show how many calls, tokens and coins each hour took — separately for every AI model. Times follow your computer's clock.
- **A clear key limit refusal.** When a key has a spending ceiling and it is used up, the app says which limit ran out — daily, weekly or total — how much is left and when it renews. The coins in your account are untouched.
- **Key limit instead of balance.** When the key may spend less than the account holds, the header shows the key's available remainder; the tooltip names both amounts.

## 0.30.1 — 25.10.2026

- **A larger header.** The logo, name, version and connection status are bigger and fit on one line; header buttons are larger and easier to hit.
- **No stray icon in window titles.** Settings, Help and other windows no longer show a tiny icon in the title bar; the taskbar keeps it.
- **The product logo in an empty dialog.** A new dialog opens with a large logo.
- **The context ring is always visible.** The ring next to the composer stands out in every theme. In an empty dialog its tooltip shows the selected AI model's context size; when it is unknown, it says so instead of showing zero.
- **A tidier configurator list.** Infobases are split into "Open" and "Recent". You can remove a recent infobase from the list or hide an open one; both ask for confirmation. Hidden infobases come back from a collapsed section. 1C itself, the infobase and its dialogs are not affected.
- **An arrow on the Send button.** Send is an up arrow; in the 1C theme the button is raspberry, as in the light theme.
- **A clean dialog history.** Internal server records no longer show up in the history as unreadable text.

## 0.29.0 — 23.10.2026

- **Open EPF names.** Refresh and chat tools identify open EPF modules and switch to the selected window.
- **More reliable module edits.** After pasting, the client confirms the text landed in the right module. When 1C gives no sign whether an edit went through, the client says so and does not suggest pasting it again blindly.
- **Check the open module.** The native 1C syntax check also works with external EPF modules, without restrictions based on the file name or module kind.
- **Current procedure in chat.** The client reads the live module's caret after you return to the composer. When 1C does not expose an exact position, it is left unspecified.

## 0.28.0 — 23.10.2026

- **Updated icon.** A lens, laptop and “1”, with a dark outline; the dark theme adds a raspberry separator above the keyboard.
- **Change your key in Settings.** Validate, apply or cancel in the same window. A failed check keeps your previous key; its status and balance are labelled separately from the new key's check result.
- **More room in Settings.** More spacing between fields, a readable comment preview, and the coin symbol after the amount.
- **Plan, Review and Trust.** A page and pencil, magnifier and outlined handshake, in blue, purple and green. Review still prepares edits in the sandbox.
- **Readable text.** Popup headings, links, errors and status text have better contrast. A narrow composer shortens the model name to keep Send visible.
- **Updated Help.** A larger logo and full product name, with clearer Russian terminology in the user guide.

## 0.27.0 — 22.10.2026

- **An individual attribute's type from the 1C property palette.** String length, numeric precision, date, boolean and observed reference types. The name, synonym and comment remain available even when the type cannot be read.
- **No guessing from names.** Composite, unknown and unreadable types are identified explicitly. Attribute lists still do not contain types.

## 0.26.0 — 21.10.2026

- **New colors and distinct surfaces.** Light and dark themes use a raspberry accent; the board, feed and composer are separated. The input has a focus border, and Auto stays green.
- **Settings in one window.** A masked key with temporary reveal, status and balance, connection check, useful links and the existing marker options.
- **Feedback from the app.** Send a review, report or feature request from Settings; a failed send keeps your draft.
- **Quote a selected phrase.** Select text in a reply and click Quote. The caret moves into the composer, and the reply footer stays visible as the input grows.
- **Themed confirmations.** Delete a task, change a key or add code to the sandbox. The info button matches its neighboring actions.

## 0.25.0 — 21.10.2026

- **Properties of one attribute.** The app reads the name, synonym and comment from a catalog or document attribute's property palette. Attribute types are the next step.
- **Fewer configurator transitions.** Opening an object module reuses the editor already open for the requested object.
- **Read messages are cleared.** After a complete panel read or a confirmed successful check, old messages no longer accumulate. The panel stays intact when an error is found.
- **Window captions follow the theme.** Help, Settings and other dialogs remain readable in dark, light and 1C themes, including when inactive.

## 0.24.0 — 17.10.2026

- **What's new and Planned right in Help.** After an update the app shows once what has changed.
- **Full dialog names.** Names are no longer cut at 40 characters. A few seconds after the reply the server gives the dialog a short meaningful name; hover over a history row to see the full name.
- **Coins stand out.** An amber coin icon next to the balance, and coins are the last column in dialog properties.

## 0.23.0 — 17.10.2026

- **The model checks a module itself.** It runs the configurator's standard module check, reads the Messages panel and fixes the error it found. It reports success only when the platform explicitly confirms there are no errors.
- **Object attributes by address.** Ask about the attributes of a catalog or document and the app reads only them, without walking forms and templates.
- **An open module is not searched for again.** If the needed object module is already active, the model works in it right away.
- **The app window no longer covers the configurator.** While the model works in 1C, "always on top" is lifted and comes back when you return to the app.
- **Model names are readable in every theme.**

## 0.22.0 — 15.10.2026

- **Open a catalog or document by name.** "Open the object module of catalog Контрагенты" — the model finds the object in the configurator and opens the module itself.
- **Object description.** Attributes, tabular sections, forms and templates of an object, read from the configurator's editor window. What is not visible, the model does not make up.
- **1C actions do not collide.** Only one chat drives the configurator at a time, and an action in the history without a confirmed result is not repeated.

## 0.21.0 — 12.10.2026

- **New header.** Version next to the name, connection status, balance with a top-up button and a connection check button.
- **Dialog properties.** Name, spending per model, deletion and export of the dialog to Markdown.
- **Offline help** — the "?" button in the header.
- **One frame per model turn.** Tool steps and the final answer are grouped; model, time, copy and quote sit in the line above the answer.

## 0.20.0 — 12.10.2026

- **Compact the context by clicking the ring.** If compaction is not possible, the tooltip says why.
- **The model sees where you are in the sandbox.** The procedure or selected fragment under the caret goes into the request — without the whole module text.
- **Task boards of other dialogs.** The model can look into the boards of neighbouring dialogs of its database.
- **Reasoning levels from the model catalog** and detailed metrics of every turn: coins, tokens, cache, time.

## 0.19.0 — 17.08.2026

- **A module from disk — without the configurator.** The sandbox got "Open file…" and "Save as…": a dump, an EDT file or someone else's code open right in the editor, and the encoding is detected automatically.
- **A long message is not cut silently.** A length counter appears near the limit and prevents sending text that is too long.

## Earlier

- **Configurator operator.** The model reads and edits code in the open configurator window, and changes are marked.
- **Sandbox with a code editor.** 1C highlighting, region folding, moving finished code to the configurator window with one button.
- **Task board.** The model plans work on the board, you edit it by hand, and the plan survives a restart.
- **Edit check.** A model edit is not written if it breaks parsing of the module.
- **One file.** The app ships as a single EXE together with its own editor engine.
