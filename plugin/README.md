# IDML Translation Precheck

Checks an InDesign IDML file before you send it to a translator, a CAT tool or a TMS. It lists text that a translation tool may drop or show by mistake, and Claude explains what to decide about each item.

It looks for six things:

- Tracked changes that were never accepted or rejected
- Text on a hidden or locked layer
- Hidden or locked frames, paths and groups
- Text on a path
- Tagged text that is not on any page
- Hidden conditional text

## Install

In Claude Code, type:

```
/plugin install idml-translation-precheck --marketplace linguist-coder/idml-precheck
```

## Examples

Attach an IDML file or give its path, then ask:

1. "Check brochure.idml before I send it to the translator."
2. "The German import is missing a paragraph. Is something in this IDML hiding it?"
3. "Check every IDML in this folder and tell me which ones need a decision before translation."

## What it runs and what it reads

The skill runs one Python script that is included in the plugin. The script reads the IDML files you name and prints a report. It changes no files, installs nothing and makes no network calls.

The report quotes the start of each affected text, so Claude sees those quotes. Check that you may share the text with Claude before you use it on a client's file.

The plugin collects no data.

## Requirements

- A session that can run Python 3.8 or later. No other packages are needed.
- An `.idml` file. In InDesign, choose File > Export and the format InDesign Markup (IDML). InDesign is not needed for the check itself.

## Limits

- A clean result means none of the six problems were found. It does not mean the file is ready for translation.
- It does not check overset text, missing fonts, broken sentences or layout, and it does not report editorial notes.
- It was tested on 49 purpose-built files from InDesign 21.6 on Windows, not on InCopy files or client production files. The [test results](https://github.com/linguist-coder/idml-precheck#test-results) are on GitHub.

Questions and bug reports: [GitHub issues](https://github.com/linguist-coder/idml-precheck/issues).

Adobe and InDesign are trademarks of Adobe. This plugin is not affiliated with or endorsed by Adobe or Anthropic.

MIT license.
