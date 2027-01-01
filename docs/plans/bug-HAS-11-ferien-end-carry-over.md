# Bug: the first school day after the Ferien is reported as a holiday

## Branching

- **Ticket:** HAS-11 (local key, no Jira)
- **Base:** `origin/main` (after HAS-10 merges) · **Branch:** `fix/HAS-11-ferien-end-carry-over`
- Ships as its own PR after HAS-10 (one behaviour per PR). This PR carries the version bump to 0.6.2
  that releases both fixes.

## Description

On 2027-01-01, `sensor.school_menu_next_school_day` reported `date: 2027-01-04`, `weekday: Montag`,
`reason: holiday`, `holiday: Weihnachtsferien Berlin`. Monday 04.01.2027 is a regular school day.
The Berlin Christmas Ferien 2026/27 run from Wed 23.12.2026 to Sat 02.01.2027. In
`calendar.schulferien_berlin` (calovo) the event has DTSTART 2026-12-23 and an exclusive DTEND of
2027-01-03. Operator, 2027-01-01: Ferien always end on the Friday before the weekend when school
starts on Monday. The first school day must never carry the holiday.

## Problem

`SchoolMenuSensor._holiday` (`sensor.py:141-148` before the fix) falls back to today's label:

```python
if self._which == SENSOR_NEXT_SCHOOL_DAY and (day - today).days > 1:
    return no_school.get(today)
```

On Fri 01.01 the target is Mon 04.01 (3 days ahead), and today is a Ferien day, so Monday gets
today's label. The same happens on Sat 02.01. This is design §HAS-8 sensor precedence **rule 4 "end of
Ferien"**. It was a deliberate rule, approved on 2026-11-16, and `test_the_end_of_the_ferien` encodes
it (rows 2027-01-01 and 2027-01-02 expect `holiday`).

## Solution

Remove rule 4. `_holiday(day)` returns `no_school.get(day)` and nothing else: a date is a holiday only
if the calendars mark **that date**. Rules 1–3 and 5 stay unchanged. So `next_school_day`:
- points to a holiday when its own date is no-school (Friday before the Ferien, and mid-Ferien weekends);
- shows `no_menu` (or the menu) on the first school day after any holiday.

## Steps to Reproduce

1. Both calendars configured (fixture `ferien_calendar()`: Weihnachtsferien 2026-12-23 … 2027-01-02
   inclusive, the same as calovo's exclusive end of 2027-01-03).
2. Clock at `2027-01-01 09:00 +01:00`.
3. `sensor.school_menu_next_school_day` → `date 2027-01-04`, `reason holiday`, expected `no_menu`.

Confirmed red on `main` @ `531fdc9` (2027-01-01): `'holiday' != 'no_menu'`.

## Root Cause Analysis

The handover's candidates, checked in order:

| # | Candidate | Verdict | Evidence |
|---|---|---|---|
| a | Holiday data / end date | ruled out | fixture and calovo agree: last day 02.01 |
| b | Inclusive vs exclusive end | ruled out | `holidays._as_local_date(is_end=True)` subtracts a day; `test_holidays.py:26-35` asserts 02.01 marked, 03.01 and 04.01 not |
| c | Holiday stretched over the following weekend | **root cause** | `sensor._holiday` rule 4 hands today's label to any `next_school_day` more than 1 day ahead |
| d | Target date vs check date / UTC | ruled out | `target_date(2027-01-01, "next_school_day")` = 04.01; the `date` attribute and the lookup both use 04.01 |

The contradiction in the handover ("a date flagged as a holiday chosen as next school day") is
explained: 04.01 was never flagged in `no_school`. The label was borrowed from *today*.

## Regression Test Value Card

| Field | Value |
|---|---|
| protects | the first school day after any no-school span is never `reason: holiday` |
| fails_when | any fallback gives `next_school_day` a label its own date does not have in `no_school` |
| why_new | the existing table asserts the opposite (rule 4); no test walks the last day of each span type |
| seam | public HA state of `sensor.school_menu_next_school_day`, real config entry, fake calendars, frozen clock |
| no_claim | does not test the calovo feed itself, or calendars that mark the Saturday/Sunday after the Ferien differently |

Boundary table (`next_school_day` → expected):

| Clock (09:00) | Case | Target | Expected |
|---|---|---|---|
| Fri 2027-01-01 | last Ferien weekday (also Neujahr) | Mon 04.01 | `no_menu` |
| Sat 2027-01-02 | Ferien Saturday | Mon 04.01 | `no_menu` |
| Fri 2026-10-30 | last Herbstferien weekday (event ends Sat 31.10) | Mon 02.11 | `no_menu` |
| Fri 2026-11-13 | single free day (Unterrichtsfreier Tag) | Mon 16.11 | `no_menu` |
| Fri 2026-12-25 | mid-Ferien | Mon 28.12 | `holiday`, Weihnachtsferien Berlin (unchanged) |
| Fri 2026-10-16 | Friday before the Ferien | Mon 19.10 | `holiday`, Herbstferien Berlin (unchanged, existing test) |

Plus, on 2027-01-01: `coordinator.no_school[2027-01-02] == "Weihnachtsferien Berlin"` and
`2027-01-03` / `2027-01-04` not in it. This is the handover's "02.01 is a holiday" criterion. 02.01 is
a Saturday, so no sensor shows it as `holiday` (`today` reports `weekend` first, rule 2).

## Relevant Files

- `custom_components/school_menu/sensor.py`: `_holiday` reduced to `no_school.get(day)`.
- `tests/test_holiday_sensor.py`: `test_the_end_of_the_ferien` rows 2027-01-01 and 2027-01-02 flip to
  `no_menu`. New boundary table above. `test_a_weekday_public_holiday_does_not_hide_a_missing_menu`
  stays green unchanged.
- `docs/0002-design.md`: HAS-8 amendment, sensor precedence: strike rule 4. Plus an amendment note
  2027-01-01 (HAS-11) with the operator's reason.
- `docs/plans/holiday-aware-empty-state.md` §3 "End of Ferien": mark it superseded by HAS-11.
- `specs/HAS-school-menu/LOOP_CLAUDE.md`: settled decisions: "a holiday never carries over to the next
  school day (HAS-11)".
- `manifest.json`, `pyproject.toml`: version 0.6.2.

## Step by Step Tasks

1. **Design amendment** (rule 4 removed, reason recorded). **Done when:** written.
2. **Red:** boundary table + `no_school` assertions. **Done when:** the 2027-01-01, 2027-01-02,
   2026-10-30 and 2026-11-13 rows fail with `holiday != no_menu`, and the unchanged rows pass.
3. **Flip** the two rows of `test_the_end_of_the_ferien`. **Done when:** they are red for the same reason.
4. **Green:** simplify `_holiday`. **Done when:** all of `test_holiday_sensor.py` and `test_holidays.py` pass.
5. **Deliberate break:** restore the fallback → the four boundary rows turn red. **Done when:** observed.
6. Consumer sweep: `grep -rn "_holiday\|no_school" custom_components tests` → only the callers listed
   here. Plan note, LOOP_CLAUDE, version. **Done when:** written.
7. Run the Validation Commands. **Done when:** all pass.

## Acceptance Criteria

- On 2027-01-01, `next_school_day` is `2027-01-04` with a reason other than `holiday`.
- The lookup marks 02.01.2027 as Weihnachtsferien and 03.01 / 04.01 as not.
- The first school day after every span in the fixture is never `holiday`. The Friday before the Ferien
  and mid-Ferien weekends still point to `holiday`.
- Bug no longer reproducible; zero regressions outside the two intentionally flipped rows.

## Validation Commands

First Validation Command (self-contained repro; fails before the fix, passes after):

```bash
cat > tests/test_zz_repro.py <<'EOF'
from tests.test_holiday_sensor import NEXT, _reason, _setup
async def test_repro(hass, freezer):
    freezer.move_to("2027-01-01 09:00:00+01:00")
    await _setup(hass)
    assert hass.states.get(NEXT).attributes["date"] == "2027-01-04"
    assert _reason(hass, NEXT) == ("none", "no_menu", None)
EOF
.venv/bin/pytest -q -p no:cacheprovider --no-cov tests/test_zz_repro.py; rc=$?; rm tests/test_zz_repro.py; exit $rc
```

Scope (changed code + adjacent):

```bash
PATH="$PWD/.venv/bin:$PATH" pytest -q --no-cov tests/test_holiday_sensor.py tests/test_holidays.py tests/test_sensor.py tests/test_card.py
PATH="$PWD/.venv/bin:$PATH" ruff check . && ruff format --check .
```

## Notes

- Behaviour change against a settled decision (HAS-8 rule 4). Operator confirmed on 2027-01-01.
- Trade-off accepted: on the last Ferien Friday, the card shows "Noch keine Menüinformationen vorhanden"
  for Monday until the week's PDF arrives. It used to show "Ferien". That is the true state.
- After release (0.6.2) in HA: update the integration. Check that `sensor.school_menu_next_school_day`
  shows 04.01 with `reason: no_menu` (or a menu) and `lines: []` (HAS-10).
