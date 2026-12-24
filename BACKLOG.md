# Backlog
<!-- bf:sec -->

Not in v1. Moved from `specs.md`. UI items are in `UI-BACKLOG.md`. Decided behavior stays in `specs.md`. The component list stays in `UI-COMPONENTS-BACKLOG.md`.

## What to check
<!-- bf:note/check -->

- Not decided: whether an SDD framework is worth using, and the format of the history redesign (fewer files). A one-file-per-block layout is sketched under the first.
- A named check in `beautifact/config.json` can be turned off. Unnamed checks stay as they are in v1.

## Parser
<!-- bf:sec -->

### PAR-2 Spec Kit scenarios
<!-- bf:req -->

Its template writes **Given**, **When**, and **Then** in one numbered line. RF-06 reads a label at the start of a list item, so the fields may not fill. Not tested yet (`SK-2`).

### PAR-3 Markdown with no node
<!-- bf:req -->

Tables, images, blockquotes, and horizontal rules reach the page as text. A task checkbox reaches it as plain `[ ]` text. A component for them needs a parser node, or must read the raw text (`NEW-6`, `MD-9` to `MD-14`).

### PAR-4 Scenario name after change 002
<!-- bf:req -->

After change `002-drop-ac-cardinality` is archived, rename the scenario «Missing When or Then is reported» to «Missing When or Then is not reported» in `openspec/specs/hints/spec.md`. Its THEN already says the shape is not reported. Change 002 could not rename it, because a MODIFIED requirement must keep every scenario name. See `design.md` K1 of change 002.

### PAR-5 Report hints in the old form
<!-- bf:req -->

Change `004-themes` removed modifiers and `|event`. A hint that still holds one, such as `<!-- bf:req.must q5rt -->`, types nothing, so the block loses its type and id on the page. Its text stays.

- PAR-5.1 Under a heading, the report says that the heading has no `bf` hint, which is misleading. Above a paragraph, nothing is reported.
- PAR-5.2 Print one line that names the old hint and the part to remove, or read the type and id and ignore the rest.
- PAR-5.3 An unindented second line in a list item has no test (`src/markdown.ts`). Found by the slice 7 mutation audit.

## Review
<!-- bf:sec -->

### RVW-1 Review state
<!-- bf:req -->

An approval, a pass or fail answer, and a reviewer note cannot be written to the source. Where they are stored is not decided (`REV-5`, `REV-6`).

## Product
<!-- bf:sec -->

### PRD-2 Is an SDD framework worth using
<!-- bf:note -->

Open question, to reason later. Whether OpenSpec, Spec Kit, or any other spec-driven framework earns its keep, against keeping the behavior in `specs.md` and the tests. No v1 change. No decision yet. One candidate shape is the next item. If this answer is no, that shape drops.

### PRD-3 One file per block
<!-- bf:sec/fold -->

A spec area is a folder of block files plus one index, not one `specs.md`. Not in v1. beautifact stays the parser ([product.md](.claude/rules/product.md)): no second command set, and no new hint syntax.

The file is one block a person reviews or an agent edits: a requirement, a scenario, a task, or a decision. Hints inside that file stay in it. A file for every hinted element is the wrong cut. A Given line would be a file, and the joiner would have to invent heading levels.

<!-- bf:code -->
```text
specs/login/index.md    # ids in reading order, nothing else
specs/login/k7m2.md     # hint id is k7m2, same as the file name
specs/login/m4q1.md     # scenario, cites ^k7m2
```

`index.md` is the order. Random ids cannot be sorted by name, and a numeric prefix would rename files on every insert. A listed id with no file is reported. A block file the index omits is reported and left out of the page.

The hint stays where it is today: the first line under the heading. Joining files with a blank line between them needs no new hint rule.

Build joins the listed files into one page, `beautifact/docs/specs/login.html`, and one history version for the area. The block files stay the bytes the agent edits. Per-block history is git. Tool history stays the joined page. A write to `k7m2.md` rebuilds that area page. Building one block file still writes that file's own page, so one block can be previewed.

The file name is the id. The hint repeats it. A mismatch is reported and not rewritten. A new block is a new file, which `bf identify` may name. That replaces `bf patch` for this layout: the agent writes `k7m2.md` and does not rewrite the area. `bf patch` stays for a single-file spec.

Citations stay `^`, `~`, and `>`. Lint already resolves an id across watched files, so a scenario file can cite a requirement file with no new mark.

One page per file needs no parser change and makes the area unreadable, so the join is the part worth building. The hook change is the other part: today a write rebuilds that file alone.

## Build
<!-- bf:sec -->

### BLD-1 Build HTML pages in parallel
<!-- bf:req -->

Build several pages at the same time when `bf build` gets more than one file. Today `src/build.ts` builds them one by one. A single file gains little.

- BLD-1.1 **Measure first:** time a build of many files, to see whether it is slow enough to matter.
- BLD-1.2 **Try first:** each file's build scans the watched files again. One shared scan may save more time than threads (several workers inside one program).
- BLD-1.3 **Can run in parallel:** reading the Markdown and creating the HTML.
- BLD-1.4 **Must stay in order:** choosing ids and saving `beautifact/ids.json`. Otherwise two files could get the same id.
- BLD-1.5 **Must not change:** the pages, ids, history, and order of messages in `beautifact/build.log`.

Not decided: whether to use threads, and how many files to build at once.

## History
<!-- bf:sec -->

### HIS-1 Redesign history to store fewer files
<!-- bf:req -->

History must be redesigned so it stops storing so many files. Today each build adds a `vNNNN.md` and a `vNNNN.html` per source ([RF-19](specs.md#L115)).

**Proposal: one JSON file of changes**

- HIS-1.1 It holds an array of arrays. Each build adds one array of change objects.
- HIS-1.2 A change is `{ line: number, action: 'A' | 'M' | 'D', content: string }`. `A` is added, `M` is modified, `D` is deleted.
- HIS-1.3 `line` counts in the previous build's version.
- HIS-1.4 To rebuild a version, apply the arrays from index 0 up to that version.

**Alternative:** keep one numbered file per build, as today.

**Cache:** built files may also be cached in a gitignored folder. The beautifact project config turns this on or off.

Not decided, noted when this was added:

<!-- bf:question/quick -->

- HIS-1.5 Whether an `A` line goes before or after its `line` number.
- HIS-1.6 The `history` limit in `beautifact/config.json` would drop index 0, which every later version needs.

## Settings
<!-- bf:sec -->

### SET-2 Safety checks can be turned off
<!-- bf:req -->

`beautifact/config.json` names each safety check to turn off. A check that is not named stays on, so one switch does not turn the rest off.

- SET-2.1 A link or image target that starts with `//`, such as `[x](//host/path)` in A53, is written as an `href` or `src`. Today [RNF-04](specs.md#L145) leaves that Markdown as text and prints one warning that names `//host/path`.
- SET-2.2 A `javascript:` or `data:` link is written as an `href`. Today the label stays text and the page has no `href` for it.
- SET-2.3 A `diagram` block's SVG is written as live markup. Today [RF-09](specs.md#L98) writes it as escaped text, so a `<script>` element and an `onclick` attribute from the Markdown never run.

## Install
<!-- bf:sec -->

### INS-9 Install helper for design systems
<!-- bf:req/fold -->

During install, the agent helps you add a design system.

- INS-9.1 It installs the library's files into the `beautifact/` folder when you want them local.
- INS-9.2 It adds the library's files to `assets` in `beautifact/config.json`.
- INS-9.3 It adds every origin the library loads from on its own, such as an icon or font library, to `trustedSources`.

### INS-10 Install a theme
<!-- bf:req/fold -->

A command and an agent wizard that install a theme. Installing a theme means taking a component library and porting it to beautifact as a theme in `beautifact/themes/<theme-name>/`: one folder per block type, one template file per variation.

- INS-10.1 The wizard asks for the theme name. With no name given, it uses the library's own name. When that folder already exists, it adds an incremental number, such as `webawesome-2`.
- INS-10.2 It writes a `default.html` and the variations for each block type, with descriptions that tell the agent where each one works best.
- INS-10.3 It may build on [INS-9](#ins-9-install-helper-for-design-systems) to add the library's files to `assets` and its origins to `trustedSources`.

### INS-12 Read block limits
<!-- bf:note/warning -->

- INS-12.1 `bf guard` compares paths as text. A symlink, junction, short name, or `\\?\` path can reach `beautifact/` and be allowed. The block only saves tokens.
- INS-12.2 The OpenCode `allow` rule for `beautifact/themes/*` goes last. It also overrides your own broader `deny` or `ask` rule for that folder.

### INS-13 Check the copy that installDir names
<!-- bf:req -->

- INS-13.1 The hooks run whatever `dist/bin.js` is in the folder `installDir` names. A cloned project can name its own folder, and `bf init` writes the hook without showing the path.
- INS-13.2 In `bf init`, compare the files in `dist/`, and the `parse5` and `entities` it loads, with those of the running `bf`. Use the folder when they match.
- INS-13.3 When they differ, show the full path and ask. Without a terminal, or with `--yes`, require `--allow-install-dir`, else use the project's own copy.
- INS-13.4 A hash in `config.json` does not help, because whoever writes the path also writes the hash.
- INS-13.5 Known limit: the check runs at `bf init` only, so a file changed by a later commit is not caught.

## Themes
<!-- bf:sec -->

### THM-9 Limit handler names that come from hints
<!-- bf:req/fold -->

- THM-9.1 With `on:click="{{$action}}"`, the Markdown can choose any handler registered on the page, including one meant for another block.
- THM-9.2 Only templates that put a placeholder in a handler name are affected, and the Markdown cannot add code.
- THM-9.3 Consider an allowed-handlers list per template, and advise fixed handler names in the themes skill.

## Local server
<!-- bf:sec -->

### SRV-3 Harden the server
<!-- bf:req -->

The security audit of change 004 found no exploit in these points:

- SRV-3.2 `linkedPart` in `src/files.ts` does not see a Windows folder mounted by volume id.
- SRV-3.3 Each `GET` reads the whole file into memory, with no size cap and no connection limit.
- SRV-3.5 An error after the headers were sent would stop the server. No request reaches that today, but streaming would.

## TDD engine
<!-- bf:sec -->

### ENG-1 Coverage for rewritten legacy tests
<!-- bf:req -->

- ENG-1.1 A change can rewrite a locked test from an archived change, such as T4.6 from change 001 in change 003. Its entry stays in the archived plan.
- ENG-1.2 The coverage check reads only the current slice's plan, so it never checks the scenario name of that entry.
- ENG-1.3 Let the coverage check read rewritten legacy entries, and map a legacy id to a renamed scenario. Change 003 `design.md` D11 lists the first case.
