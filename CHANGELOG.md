# Changelog

## 1.3.0

- New: Pause button in the top tab bar (next to Mock Regional). While paused, battles and challenges are ignored, so playing friends with the same team no longer adds sets to your run. The state persists across reloads and the badge shows PAUSED.

## 1.2.4

- Fix: false "different team" alert. Abilities are no longer compared (a Mega's ability differs between the teambuilder and the battle), and the 1.2.1 base-species change that broke Basculegion-F is reverted.

## 1.2.3

- Diagnostics: the "team differs" console line now uses the [MockRegional] prefix and prints both full teams.

## 1.2.2

- Fix: a stale "different team" alert left over from an earlier page load no longer attaches to a new set, and an open alert clears itself once the team sheet shows your team is the same.

## 1.2.1

- Fix: false "This team differs from your regional team" alert at the start of a set. Teams are now compared by base species, so Mega/gendered formes listed differently in the battle team sheet no longer count as a different team. A real mismatch is now logged to the console with the exact difference.

## 1.2.0

- Add a "Mock Regional" button to the top-left tab bar next to Home to open the helper. The floating bottom-right badge is now only a fallback when the tab bar is not found.

## 1.1.1

- Fix: playing on after elimination now ends with the phase you were eliminated in (Day 1 stops after the last Day 1 round instead of carrying into Day 2 rounds).

## 1.1.0

- Continue playing after elimination: a "Continue playing" button on the run summary, and a setting to keep playing by default. Remaining rounds are recorded for practice, with an "End run & start new" button.

## 1.0.1

- Rename the data export to battle data export.

## 1.0.0

- Show the version in the tab header.
