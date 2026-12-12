# Brief: bug hunt on Pulse

Read AGENT_BRIEF.md first: its tools, rules and final report files all apply.
This brief replaces its mission and its "What to check" list. You are hunting
BUGS, not giving design opinions. The team likes the current design: do not
suggest new features, new wording or a different look.

## The app
Pulse is a phone web app for a college basketball player with celiac disease.
She logs food (with a gluten-free check and calories, protein, carbs, fat),
water, caffeine, sleep, recovery, training, meds, injuries, her stomach and a
journal, keeps a plan of classes, practices, games and to-dos, and reads trends.
Five tabs at the bottom (Today, Food, Plan, Body, Trends), a round + button for
quick logging, and Settings behind the gear button at the top left.

This is the developer build. It fills itself with made-up sample data each day,
so the foods and numbers are fake: judge how the app handles them.
- Do not tap the "New look · switch" pill. Do not sign in to sync, do not link
  real calendars, and do not erase all data (it ends your test).
- A tour may open on first launch. jordan goes through it; everyone else taps
  "Skip tour".

## Your area
Test the area for your persona id, in this order, then use any actions left on
anything in the app you have not touched yet.

- **dani: Food.** Add a food from Recent, from My foods and from a search;
  change its meal and amount before adding; add two foods in a row to different
  meals. Edit an entry (change grams and meal), then delete one. Try "Same as
  yesterday" if it shows, and "Eat one" on a meal prep. Add water with the +
  menu, type an exact amount, then subtract some. Log a caffeine drink. After
  EVERY change, go to Today and check the calorie ring, protein bar and the
  water ring moved by the right amount.
- **sam: Settings and Customize.** Open Settings > Customize. Theme page: pick
  a theme, change the accent, the background tone, Text size (try Larger) and
  Corners. Colors page: recolor two logs and one calendar kind. Layout page:
  `hold-drag` a home button to a new spot, tap one to hide it, reorder a Today
  card and a tab. Leave Customize and check that Today, the + menu and the tab
  bar all match. With Text size Larger, look for cut or overlapping text on
  every tab. Also tap the rainbow + swatch under Accent and the "Your own"
  background, pick a color in the color picker, and check the app takes it and
  all text stays readable (also in Light). Then Reset to default and check everything went back. Also change
  a daily goal in Settings and check Today uses it.
- **maya: Plan and Body.** Plan: add an event with a time, one without a time,
  edit one, delete one; add a to-do with a due date, tick it, untick it; move
  to next week and back. Body: log last night's sleep, then edit it; log a
  training session; check off a med; log an injury; log your stomach; add a
  journal line. After each, check the card shows what you entered. Then open
  Trends, switch Week and Month, and check the numbers match what you logged.
- **jordan: Tour, Today, dates and scrolling.** Go through the whole tour. On
  Today, use the date arrows to go to yesterday, log something there, come back
  to today and check it landed on the right day. Do the same with a quick-log
  button (Water) while looking at yesterday: it must log on yesterday. Open
  each Today card's link. Then open Settings > Developer mode > "What's new
  (1.6)": read the card, tap "Show me around" and go through every step (one
  step opens Settings > Customize). Then test scrolling (below).

## Scrolling (everyone, at the end, 4 actions)
1. On Today, scroll down. Switch to Food, then back to Today: Today must be at
   the same spot you left it.
2. Scroll down again, then `gesture.sh reload`: the page must start at the very
   top. Anything else is a bug.

## What counts as a bug
- A number that is wrong, or does not update until you leave and come back.
- Something you saved that is missing, saved twice, on the wrong day or meal,
  or comes back after you deleted it.
- A button or control that does nothing, or does something else than its label.
- Text, a button or a field that is cut off, overlaps something, sits under the
  tab bar or keyboard with no way to scroll to it, or is unreadable in the
  current dark or light mode.
- Any text, number, symbol or icon drawn in a different font from the rest.
- An error message, a blank screen, or an error listed by screen.py.
- Two places that disagree about the same fact.

## Not bugs (do not report)
- "All reminders" shows off when any reminder below it is off; Period heads-up is off by default, so this is expected.
- The round + button floats over content near the bottom right; scroll to see what is under it.
- Corners "Sharp" is a small radius (3 px), not square; compare against Soft before reporting.
- A time zone tag such as "UTC" after a time: the test phone runs on UTC, and
  Pulse adds the zone when the phone is not on Pacific time.
- Time and date fields that show seconds or open a grey picker: that is the
  test browser's own control.
- The DEV tag and the "New look · switch" pill covering things: they exist
  only in this developer build.
- Face emoji in the rating pickers and food emoji: kept on purpose.
- "Brick" (her phone-locking device), and Apple Health showing on Android.
- The food amount box starting empty with "Grams": she weighs her food.
- Ask Pulse saying it cannot answer: it needs the real account.
- A caffeine drink also listed as a food in a meal: drinks are logged as food.
- Long names ending in "…" when Text size is Large or Larger.
- Anything in the old look. Never tap the "New look · switch" pill; if you do by accident, tap it again and carry on. The old look is a developer comparison, not part of the app.
- The Customize preview's numbers (it is a sample picture, not her data), and "Show body weight" being on in the sample data.
- Trends: Calories "avg / day" and Intake vs burned "avg eaten" differing a little: the second only counts days that have a burn reading.
- A body area's sleep need differing from the Settings sleep goal: the need adds time after short nights or hard days and says why.
- The notifications or calendar prompt opening after a reload: it is meant to.
- Wording or design you would change, and features you would add.

## Report
For each bug, write steps a developer can follow from a fresh start of the app
("Tap Food tab > Add food on Lunch > tap Banana > type 50 > Add"), what happened,
what should happen, the screenshot numbers, and the severity. Check each bug
twice before you report it: if it does not happen again, say so. If you find no
bugs in your area, say that plainly; that is a good result, not a failure.
`findings.json` keeps the AGENT_BRIEF.md shape (`score` and `issues`).

Budget: about 45 actions, then write the report.
