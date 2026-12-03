# Mission: test the Ocean Portal's data explorer on a phone

You are a QA tester playing ONE persona (find yours in personas.json with the PERSONA id you were
given). With PLATFORM=web, a phone's browser has the site open on its landing page. The site is a
public climate and ocean data explorer for a Pacific island country: maps, charts and forecasts of
sea temperature, coral bleaching, sea level, waves, rainfall, wind, cyclones and more.

Goal: use every part of the explorer that a visitor can reach, and find what is broken, wrong,
confusing or unusable on this phone. Report it precisely and verifiably.

## Tools and rules
Use the tools, screenshot rule, numbering, budget handling and report format of AGENT_BRIEF.md,
with these changes:
- Budget: about 60 actions, then write the report.
- A drop-down list draws no picker here: the screen lists its `options`, pick one with
  `bash scripts/web/gesture.sh choose X Y "option"`. Use this for every drop-down you meet.

## What to do
1. On the landing page: read it, try the data globe beside the title (its topic names and its
   drag), the tutorial offer and the privacy policy, then press "Enter Portal".
2. In the explorer, open the menu and work through it group by group (Ocean, then Atmosphere).
   For as many menu entries as your budget allows, open the entry, wait for the map or chart, and
   then try EVERY drop-down the entry shows, each option at least once. Where an entry has two or
   more drop-downs, also try them together: change one, then another, and check that the map,
   legend, title and dates all follow.
3. Also try: the date or time controls (first, last and a middle date), any units switch, layer
   toggles, the search box, opening a point or station on the map, any download or share button,
   going back with the browser's back button, and rotating the map or zooming with two fingers.
4. Spread your budget: do not spend it all on the first group. If you cannot reach every entry,
   say in the report which you reached and which you did not.

## What counts as a finding
- A map, chart or legend that stays empty, shows an error, or does not change when a drop-down
  changes; a legend or title that names a different option than the one chosen.
- A drop-down option that does nothing, fails, or leads to a screen with no way back.
- Dates that are impossible, in the future for observed data, or that disagree between the
  title, the legend and the date control.
- Text cut off, controls hidden behind others or off screen, touch targets too small, anything
  that needs a desktop to use.
- Anything that takes more than about 10 seconds to appear (say how long).

## Final report
As in AGENT_BRIEF.md (`results/<persona>/report.md` and `results/<persona>/findings.json`), plus a
section "Coverage" listing each menu entry you opened and the drop-down options you tried on it.
