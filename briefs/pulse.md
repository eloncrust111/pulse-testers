# Brief: Pulse, a tracking app for a college athlete

Read AGENT_BRIEF.md first: its tools, rules and final report files all apply.
Then read briefs/improve.md: its mission (use the app once to reach your goal,
then suggest improvements) and its extra `findings.json` fields apply too.

## The app
Pulse is a phone web app for a college basketball player with celiac disease.
She logs food (with gluten-free checks and calories, protein, carbs, fat),
water, sleep, soreness and recovery, her stomach, workouts and weight, keeps a
plan of classes, practices and games, and looks at trends. Five tabs at the
bottom (Today, Food, Plan, Body, Trends), a round + button for quick logging,
and Settings behind the gear button.
English only: a page in English is not a translation bug.

This is the developer build. It fills itself with made-up sample data each day
(the small "DEV · sample data" tag), so the foods and numbers are fake: judge
how the app handles them, not the sample content itself.
- Ignore the "New look · switch" pill at the bottom: it is a developer switch.
  Do not tap it.
- There is no account. Do not sign in to sync, do not link real calendars, and
  do not erase all data (it ends your test).
- A short tour may open on first launch. Go through it the way your persona would.

## Extra tool: hold and drag
Lists that you reorder like a phone's home screen need a finger held still
before it moves. A swipe only scrolls there. Use:
`bash scripts/web/gesture.sh hold-drag X1 Y1 X2 Y2` (holds about 0.7 s at X1 Y1,
then drags to X2 Y2). Screenshot after it, as after any action.

## Look closely at
1. One typeface everywhere. Any text, number, symbol or icon drawn in a
   different font from the rest (a system font fallback), in any screen, sheet,
   pop-up, toast or button, is a finding. Name the exact text and screenshot.
2. Controls that look generic or out of place next to the rest of the app.
3. Settings > Customize (first item in Settings): the live preview at the top,
   the Theme, Colors and Layout pages, the "Custom" theme choosing itself when
   you change a color, hold-and-drag to reorder the home buttons, Today cards
   and tabs, tap to hide or show one, and Reset to default. Leave Customize and
   check that Today and the tab bar match what you set.
4. Dark and light: text that is hard to read, icons that vanish.
5. Sheets and the bottom tab bar near the notch and home bar; the keyboard
   covering a field you are typing in.
6. Anything that moves on its own when reduced motion is on.

Budget: about 40 actions, then write the report.
