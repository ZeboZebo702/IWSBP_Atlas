# Programme files

One text file per workshop, `iwsbp<year>.txt`, copied by hand:
- IWSBP 2018-2026 from the programme page of that workshop on https://www.informatik.uni-bremen.de/iwsbp/;
- IWSBP 1994, 1996, 2006, 2008, 2012 from the old pages of the workshop at TU Freiberg, read in the
  copies kept by the Internet Archive (web.archive.org);
- IWSBP 1998-2004, 2010, 2014, 2016 from the table of contents of the printed proceedings, scanned by
  the German National Library (d-nb.info) or by TIB Hannover (gbv.de). These have no sessions, chairs or talks.
The file is named in `data/workshops.yaml` (field `program`).

## Format

One item per line. `|` separates the title from the people, `;` separates people.

```
# IWSBP 2022 (15th)
# source: https://www.informatik.uni-bremen.de/iwsbp/2022/program.php (fetched 2026-12-02)
# Corrections of the page are written here, one by one.
@session Session 1: Retiming | Chair One; Chair Two
Characterization of Feasible Retimings | Philip Chong; Robert K. Brayton
@keynote Title of the keynote | Speaker
@panel Title of the panel | Qiang Xu [moderator]; Panelist One; Panelist Two
```

- A line with no `@` is a **paper** of the workshop.
- `@keynote`, `@invited`, `@talk`, `@panel` are talks that are not papers.
  They are shown in the atlas, but they never change the paper numbers.
- `@session` starts a session and names its chairs (the part after `|` may be empty).
  Papers and talks below it belong to that session until the next `@session`.
- A role in square brackets: `[moderator]`, `[organizer]`. Chairs get the role `chair`.
- A fuller name in braces, when the printed one would be mixed up with another person:
  `C. Liu {C. L. Liu}` (printed "C. Liu", but this is C. L. Liu, not the C. Liu of 2003).
- Lines starting with `#` are comments.

## Rules

- Names are written "Given Surname", as printed. Names printed "Surname, Initial."
  are turned around ("Acosta, A.J." -> "A.J. Acosta").
- An obvious typo of the page is corrected, and the correction is written in a
  comment at the top of the file ("Sapatneker" -> Sapatnekar). Nothing else is changed.
- Affiliations, times and rooms are left out.
- Each file says where it was copied from and when (`# source:` line).
- Known gaps are written at the top of the file with the word `GAP`.
