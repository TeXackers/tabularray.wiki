All notable changes to this package will be documented here.
The format is based on [Keep a Changelog](https://keepachangelog.com).

# [v2025A] - 2025-04-01

## Added

- Load `tabularray` libraries in external files ([#532])
- Evaluate inner specifications with `functional` library ([#270])
- Document how to use color models with `functional` library ([#106])
- Add `tikz` library for drawing on short or tall tables ([#29], [#552])
  - Create cell nodes `i-j` and table node `table` for each table
  - Create `tblrtikzbefore` and `tblrtikzafter` environments
- Add `measure=vstore` option to `varwidth` library ([#549])
- Add `\AddToTblrHook` and `\AddToTblrHookNext` commands ([#197])
- Add `\DeclareTblrKeys` and `\SetTblrKeys` commands ([#547])
- Allow `U`/`V`/`W`/`X`/`Y`/`Z` in from-part of `odd`/`even` selector ([#385])
- Ensure the converted index of `U`/`V`/`W`/`X`/`Y`/`Z` is positive ([#385])
- Add benchmark tests and publish results to `gh-pages` branch ([#480])
- Add new chapter "Experimental Interfaces" in the manual
- Document math cells cannot include multiline math ([#491], [#492])

## Changed

- Support old TeX Live releases published in previous three years
- Make `measure` setting apply to subtables in `varwidth` library
- Set `measure=vbox` as default in `varwidth` library ([#540])
- Make `hook` library depend on `varwidth` library ([#179])
- Set `measure=vstore` as default in `hook` library ([#179])
- Rename all key paths and add `tabularray` prefix to them ([#547])
- Raise an error for using an undefined template in `\SetTblrTemplate` ([#517])
- Replace `x`-type expansions with `e`-type expansions ([#560])
- Replace `\verb` commands with meaningful commands in the manual
- Improve documentation for `booktabs` library ([#443])

## Deprecated

## Fixed

- Fix expansion errors with border text ([#303])
- Fix undeclared variables and inconsistent assignments ([#22])
- Fix `X`-column errors from `\hfuzz=\maxdimen` setting ([#445])
- Fix misspelled variable name of `\lTblrCellRightBorderColorTl` ([#476])
- Fix missing `tblr` prefixes in some variable names ([#469])
- Suppress "table-width-too-small" warning if table width is not set ([#497])

## Removed

- remove deprecated inner key `verb` ([#530])
- drop support for TeX Live 2020 and 2021

# [v2024A] - 2024-02-16
  - fix undefined props with latest l3kernel (#22, #474) 
  - add experimental `hook` and `html` libraries (#197)
  - only run code of the same library once (#364)
  - fix incorrect `longtblr` pagebreaks before sectioning commands (#361)
  - expand multiple macros with outer key `expand` (#77)
  - update rollback release 2021 to version 2021R

# [v2023A] - 2023-03-01
  - mark inner key `verb` as obsolete for future removal (#104, #294, #358, #370)
  - add experimental `\lTblrMeasuringBool` for measuring phase (#179)
  - allow to evaluate all functions in the table body (#254)
  - fix vline positions when `belowpos=0` (#272)
  - add `\empty` as a table command (#328)
  - allow to define `\relax` as a table command (#328)
  - fix wrong `capcont` template when `label=none` (#335)
  - extend from `X-Z` to `U-Z` for the last children (#353)
  - add new chapter "Tips and Tricks" in manual

# [v2022D] - 2022-11-01
  - add inner key `delimiter` and its `left` and `right` subkeys (#300)
  - fix wrong delimiter positions of delimited matrices in `amsmath` library (#300)
  - add `\tblrcontheadname` and `\tblrcontfootname` for `babel` translations (#167)
  - allow setting multiple environments at the same time (#37)
  - add `nameref` and `zref` libraries (#256)
  - fix a mistake in storing styles of elements (#286)

# [v2022C] - 2022-07-01

  - fix wrong calculation of border sizes (#260)
  - avoid adding struts before and after cell text (#265)
  - fix extra line breaks when cells begin or end with CJK punctuations (#145, #257)
  - make `\pagebreak` and `\nopagebreak` accept an optional argument (#259)
  - restore table commands before building cells (#31)
  - share `rownum` and `colnum` counters (#269, davidcarlisle/dpctex#33)
  - replace TeXSE with TopAnswersTeX in support sites

# [v2022B] - 2022-06-01

**It is in Overleaf installation of [TeX Live 2022](https://www.overleaf.com/blog/tex-live-2022-now-available).**

  - provide `functional` library for doing functional programming in tables (#81)
    + add outer specification `evaluate` for file inputting and table building
    + add inner specification `process` for cell summing and conditional styling
    + add `\cellGetText`, `\cellSetText`, `\cellSetStyle`, `\rowSetStyle`, `\columnSetStyle`
  - make `tabularray` correctly nest in `align` environment (#143)
  - add `guard` option in `siunitx` library (#175)
  - fix wrong page breaks of long tables with positive `\parskip` (#203)
  - fix missing first and last hlines in subtables (#227)

# [v2022A] - 2022-03-01

  - make justifying the default in table cells (#69)
  - make justifying the default in table head/foot (#174)
  - make \TblrNote overlap to the right side by default (#198)
  - restore paragraph parameters in table head/foot (#181)
  - fix multiline nonnumeric cells in `siunitx`'s `S` columns (#90)
  - fix wrong cell widths when using `font=\boldmath` option (#137)
  - fix `@` expression in math mode (#138)
  - fix vlines that cross double hlines caused by span cells (#141)
  - fix wrong counters in math mode for `counter` library (#154)
  - fix wrong cell widths caused by `counter` library (#162)
  - fix wrong widths of enumerate cells caused by `hyperref` (#196)
  - don't add `headsep`/`footsep` if table head/foot is empty (#86)
  - normalize `\NewSomeThing` and `\DefSomeThing` commands (#115)
  - add `longtabs` and `talltabs` environments in `booktabs` library (#170)
  - add `stretch=-1` option for removing vertical space around lists (#99)
  - add an optional argument to `odd` and `even` selectors (#105)
  - add new interfaces `hborder` and `vborder` (#183)
  - add `pagebreak=yes/no/auto` options to `hborder` (#165)
  - add `baseline` key for aligning table at any row (#72)
  - remove `\firsthline` and `\lasthline` commands (#72)
  - remove `\multicolumn` and `\multirow` commands (#28)
  - allow to rollback to version 2021 by `\usepackage{tabularray}[=v2021]` (#28)
  - update change log on wiki page of the project (#95)
  - rename `README` as `README.txt` and add `CONTRIBUTING.txt` (#178)

# [v2021Q] - 2021-12-01

  - fix missing last row (#114)
  - use `\thetable` in `caption-lot` template (#126)
  - add missing `\therownum`, `\thecolnum`, `\therowcount`, `\thecolcount` (#129)

# [v2021P] - 2021-10-01

  - fix lost lines in some long tables in PDF readers (#88)
  - add `counter` library for manipulating LaTeX counters (#89)
  - add `mode` option for cells/columns/rows (#45)
  - allow to modify `fg` settings (#62)
  - allow to modify `cmd` settings (#57)
  - define `+array`, `+cases`, `+pmatrix`, etc with `amsmath` library (#87)
  - use `\tablename` in `caption-tag` templates (#103)
  - fix an error caused by `verb` option (#112)
  - update `endpos` and `expand` options in the manual (#92, #110)

# [v2021N] - 2021-09-01

  - add crossing and trimming options for hlines and vlines (#55)
  - add trim options for `\cmidrule` command (#41)
  - add vertical spaces below and above booktabs rules (#79)
  - add `\morecmidrules`, `\specialrule` and `\addlinespace` for booktabs
  - add `varwidth` library for using enumerate inside cell text (#36)
  - add simple template for caption and capcont (#70)
  - fix bug in including `\linewidth` graphics in `X` columns (#80)
  - fix disappeared borders around colored cells in Adobe Acrobat (#76)
  - fix wrong span widths with `hspan=minimal` option (#71)
  - change pdfborder setting only inside `tblr` environment (#33)
  - fix bug with tabularray and shortverb `|` (#58)
  - fix bug with extra space at the end of a multiline cell (#48)
  - remove `\par` tokens at the beginning and at the end of cell text (#32)
  - fix blank page in long tables when using `\newpage` command (#39)
  - fix blank page after `\section` starts at the top of a page (#42)

# [v2021M] - 2021-08-01

  - expand every occurrence of the specified macro once (#18, #23)
  - provide some table commands (T-F-S/csvsimple#12)
  - use `X`, `Y`, `Z` for the last three childs in child selectors (#24)
  - support `\verb` command via `verb` option (#13)
  - implement `s` column for `siunitx` library
  - fix empty table pages with only one row (#38)
  - implement `\\*`, `\nopagebreak` and `\pagebreak` (#30)
  - define `empty` template for every elements
  - implement `\caption[]{text}` and `\caption*{text}` (#25)
  - implement floatable tall tables (#26)

# [v2021L] - 2021-07-01

**It is in Overleaf installation of [TeX Live 2021](https://www.overleaf.com/blog/tex-live-2021-now-available).**

  - add full support for long tables with `longtblr` environment
  - add templates for caption and continuation text and table footnotes
  - add templates `firsthead`, `middlehead`, `lasthead`, `firstfoot`, `middlefoot`, `lastfoot` (#12)
  - add `\DefTblrTemplate`, `\SetTblrTemplate`, `\UseTblrTemplate` and `\ExpTblrTemplate`
  - add `\SetTblrStyle` for setting color, font, alignment, parindent and hangindent
  - add `\NewTblrTheme` command for defining new themes for long tables
  - replace `\SetTblrDefault` with `\SetTblrInner` for setting inner specifications
  - add `\SetTblrOuter` command for setting outer specifications
  - add `\NewTblrEnviron` command for defining new `tblr` environments
  - add `\UseTblrLibrary` command and `booktabs`, `diagbox`, `siunitx` libraries
  - provide `\leftsep`, `\rightsep`, `\abovesep` and `\belowsep` for cell text
  - add options for distributing span sizes evenly to columns or rows (#3)
  - keep row height and column widths even if all cells in them are spanned (#15)
  - fix font option for multiline cells (#17)
  - add `preto`/`appto`/`cmd` options for cells/rows/columns (#18)
  - fix problem with `\relax` after `\\` or `\hline` (#20)
  - update the manual and add three chapters

# [v2021K] - 2021-06-05

  - make it run much faster by using less property lists
  - fix child selectors with more than nine childs
  - allow to change `rulesep`
  - add `fg` and `font` options
  - include old version as `tabularray-2021.sty`

# [v2021J] - 2021-05-25

  - compatible with TeX Live 2020
  - document `\SetTblrTracing` command
  - avoid "need 0.0pt more!" warnings

# [v2021H] - 2021-05-13

  - first public release

[#22]: https://github.com/lvjr/tabularray/issues/22
[#29]: https://github.com/lvjr/tabularray/issues/29
[#106]: https://github.com/lvjr/tabularray/issues/106
[#179]: https://github.com/lvjr/tabularray/issues/179
[#197]: https://github.com/lvjr/tabularray/issues/197
[#270]: https://github.com/lvjr/tabularray/issues/270
[#303]: https://github.com/lvjr/tabularray/issues/303
[#385]: https://github.com/lvjr/tabularray/pull/385
[#443]: https://github.com/lvjr/tabularray/pull/443
[#445]: https://github.com/lvjr/tabularray/issues/445
[#469]: https://github.com/lvjr/tabularray/issues/469
[#476]: https://github.com/lvjr/tabularray/issues/476
[#480]: https://github.com/lvjr/tabularray/issues/480
[#491]: https://github.com/lvjr/tabularray/issues/491
[#492]: https://github.com/lvjr/tabularray/issues/492
[#497]: https://github.com/lvjr/tabularray/pull/497
[#517]: https://github.com/lvjr/tabularray/pull/517
[#530]: https://github.com/lvjr/tabularray/issues/530
[#532]: https://github.com/lvjr/tabularray/issues/532
[#540]: https://github.com/lvjr/tabularray/issues/540
[#547]: https://github.com/lvjr/tabularray/issues/547
[#549]: https://github.com/lvjr/tabularray/issues/549
[#552]: https://github.com/lvjr/tabularray/issues/552
[#560]: https://github.com/lvjr/tabularray/issues/560

[Unreleased]: https://github.com/lvjr/tabularray/compare/2024A...HEAD
[v2025A]: https://github.com/lvjr/tabularray/compare/2024A...2025A
[v2024A]: https://github.com/lvjr/tabularray/compare/2023A...2024A
[v2023A]: https://github.com/lvjr/tabularray/compare/2022D...2023A
[v2022D]: https://github.com/lvjr/tabularray/compare/2022C...2022D
[v2022C]: https://github.com/lvjr/tabularray/compare/2022B...2022C
[v2022B]: https://github.com/lvjr/tabularray/compare/2022A...2022B
[v2022A]: https://github.com/lvjr/tabularray/compare/2021Q...2022A
[v2021Q]: https://github.com/lvjr/tabularray/compare/2021P...2021Q
[v2021P]: https://github.com/lvjr/tabularray/compare/2021N...2021P
[v2021N]: https://github.com/lvjr/tabularray/compare/2021M...2021N
[v2021M]: https://github.com/lvjr/tabularray/compare/2021L...2021M
[v2021L]: https://github.com/lvjr/tabularray/compare/2021K...2021L
[v2021K]: https://github.com/lvjr/tabularray/compare/2021J...2021K
[v2021J]: https://github.com/lvjr/tabularray/compare/2021H...2021J
[v2021H]: https://github.com/lvjr/tabularray/compare/2021G...2021H
