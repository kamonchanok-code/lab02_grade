# Lab L2 – Grade function and layout (starter)

COE67-332, T2 (Lab L2), PI 1-2. You write a grade function in Dart with the course
grading scale, a small `Student` class, and a screen of result cards that fits a
phone in **portrait** (cards stacked in a Column) and in **landscape** (cards side by
side in a Row) without the yellow-black overflow stripes.

`lib/main.dart` and `lib/grade.dart` already exist with placeholders, so the project
and the tests compile. You replace the code at every `// TODO(Step N)`.
Use made-up names only.

## How to run

```
flutter create . --project-name lab02_grade --platforms=android,web --empty
flutter pub get
flutter run        # pick the Android emulator, or -d chrome
flutter test
```

`flutter create .` only adds the missing platform folders (android/, web/) and the
other generated files. It keeps your `lib/` and `test/` as they are.
Run the commands one per line (PowerShell 5 on the lab PCs does not accept `&&`).

On the starter, `flutter run` shows "TODO: Steps 3–5" and `flutter test` passes with
every test **skipped**.

## Files

| File | What it is |
|---|---|
| `lib/grade.dart` | `gradeFor()` (Step 1), `Student` getters and `average()` (Step 2) |
| `lib/main.dart` | `GradeApp`, the made-up `students`, `GradePage` (Steps 3 and 5), `ResultCard` (Step 4) |
| `test/grade_test.dart` | Unit tests for `gradeFor`, `Student`, `average` (skipped until Steps 1–2) |
| `test/grade_page_test.dart` | Widget tests: portrait, landscape, long name, no overflow (skipped until Step 5) |
| `answers_template.md` | Start your `answers.md` from this (TH and EN) |

## Steps and TODOs

| Step | Where | What you do |
|---|---|---|
| Setup | terminal | `flutter create .` as above, `git init`, first commit "L2: starter", create the empty repo `lab02_grade`, push |
| 1 | `grade.dart` | `gradeFor()`: RangeError outside 0–100, then one `if` per band from A down, last `return 'F'`. Un-skip its test group. Commit |
| 2 | `grade.dart` | `displayName` with `??`, `grade` getter, `average()` with a for-in loop. Un-skip. Commit |
| 3 | `main.dart` `GradePage` | Title `'Lab L2 · <your ID>'`; Padding > Column: average text, gap, one `ResultCard` per student |
| 4 | `main.dart` `ResultCard` | Card > Padding > Row: CircleAvatar(grade), SizedBox(16), Expanded > Column(name, score). Screenshot **S1** (portrait). Commit |
| 5 | `main.dart` `GradePage` | Expanded > LayoutBuilder: width > 600 → Row of Expanded cards, else Column. Un-skip the widget tests. Rotate the emulator, screenshot **S2** (landscape). Commit and push |
| 6 | `answers.md` | Fill in the test table with real results, answer Q1–Q3, commit "Add L2 answers", push |

## Test table (copy into answers.md and fill in "Actual")

| Type | Input or action | Expected | Actual |
|---|---|---|---|
| Normal | `gradeFor(85)` | A | |
| Boundary | `gradeFor(80)` and `gradeFor(79.9)` | A and B+ | |
| Boundary | `gradeFor(50)` and `gradeFor(49.9)` | D and F | |
| Failure | `gradeFor(101)` | RangeError | |
| Layout | portrait | cards stacked, no stripes | |
| Layout | landscape | 3 cards in one row, long name wraps | |

## What to hand in (Google Classroom, by Thursday 23:59 before the T3 class)

Attach each file separately. Every file name starts with your student ID.
Do not zip, and do not hand in the whole project (no `build/`, `.dart_tool/`, `android/`, `ios/`, `pubspec.lock`).

| File | Content |
|---|---|
| `ID_L2_main.dart` | your `lib/main.dart` |
| `ID_L2_grade.dart` | your `lib/grade.dart` |
| `ID_L2_S1.png` | the app in portrait, your ID in the AppBar |
| `ID_L2_S2.png` | the app in landscape, cards in one row, no yellow-black stripes |
| `ID_L2_answers.md` | Q1–Q3, test table, AI use |
| link | your Git repo (Add → Link), pushed (any number of commits) |

Late work is always accepted: up to 7 days late −0.2, more than 7 days −0.5, more than 2 weeks −0.9 (from the 2-mark total).
