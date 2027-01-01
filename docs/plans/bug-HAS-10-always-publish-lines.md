# Bug: menu sensors drop `lines` on days without a menu

## Branching

- **Ticket:** HAS-10 (local key, no Jira)
- **Base:** `origin/main` · **Branch:** `fix/HAS-10-always-publish-lines`
- Ships as its own PR, separate from HAS-11 (one behaviour per PR).

## Description

On a day without a menu (`weekend`, `holiday`, `no_menu`), `sensor.school_menu_today` and
`sensor.school_menu_next_school_day` publish no `lines` attribute. Spook's "unknown referenced
attribute" check raises a repair for every template that reads it, e.g. the helper
`sensor.speiseplan_kuche` and dashboard `zuhause-fluvy`, view `bvg`. The repairs come back on every day
without a menu.

## Problem

`SchoolMenuSensor.extra_state_attributes` (`sensor.py`) has three return paths. Only the menu path sets
`ATTR_LINES`. The weekend path (`day is None`) and the no-menu path (`menu is None or not menu.lines`)
return without it.

## Solution

Set `lines` on all three paths: `[]` when there is no menu, `list(menu.lines)` when there is one.
Everything else stays as it is: the state `none`, `reason`, `holiday`, `weekday` and `date`. `main`,
`side` and `dessert` stay menu-only. Existing consumers already use `state_attr(e, 'lines') or []`
(README card) and check for the state `none`, so they keep working.

## Steps to Reproduce

1. Both calendars configured (fixtures `ferien_calendar()` / `workday_calendar()`).
2. Clock at `2027-01-01 09:00 +01:00` (Ferien, Friday).
3. `hass.states.get("sensor.school_menu_today").attributes.get("lines")` → `None`, expected `[]`.

Confirmed red on `main` @ `531fdc9` (2027-01-01): `assert None == []`.

## Root Cause Analysis

Design §4.3 lists `lines` as part of the menu-day attributes only. The sensor follows that. The cause
is in the attribute contract, not in the data: the two early returns were written as "no menu → no
menu attributes". The fix belongs in the one shared place that builds the attributes
(`extra_state_attributes`), not in each consumer.

## Regression Test Value Card

| Field | Value |
|---|---|
| protects | `lines` is present on both menu sensors for every reason: `weekend`, `holiday`, `no_menu`, menu |
| fails_when | any return path of `extra_state_attributes` leaves out `lines`, or publishes `None` where `[]` belongs |
| why_new | no test asserted that the attribute is present without a menu; `test_sensor.py:71` only reads `lines` on a menu day |
| seam | public HA state (`hass.states.get(...).attributes`), driven by the real config entry and fake calendars |
| no_claim | does not check Spook itself, or `main`/`side`/`dessert` on no-menu days (unchanged, out of scope) |

## Relevant Files

- `custom_components/school_menu/sensor.py`: `extra_state_attributes`, all three paths.
- `tests/test_holiday_sensor.py`: one table test, (clock, sensor) → `lines`, for `holiday` and `no_menu`.
- `tests/test_sensor.py`: `weekend` and menu rows (`lines == []` on a Saturday; menu day unchanged).
- `docs/0002-design.md`: §4.3 row `lines`, "always present; `[]` without a menu". Amendment note
  2027-01-01 (HAS-10).
- `README.md:18`: attribute description.
- `specs/HAS-school-menu/LOOP_CLAUDE.md`: settled decisions, one line.

## Step by Step Tasks

1. **Design amendment** in §4.3 + amendment note. **Done when:** written (standing rule: design first).
2. **Red:** table test over `holiday` (2027-01-01 today), `no_menu` (2027-01-04 today, no stored week),
   `weekend` (2027-01-02 today) and a menu day. It asserts `lines == []` / the menu lines on both
   sensors. **Done when:** fails with `None == []` on the three no-menu rows only.
3. **Green:** add `ATTR_LINES: []` to the weekend dict and the no-menu path. **Done when:** new test
   green, existing `test_sensor.py` / `test_holiday_sensor.py` / `test_card.py` unchanged and green.
4. **Deliberate break:** remove `lines` from one path → exactly its row turns red. **Done when:** observed.
5. README + LOOP_CLAUDE line. **Done when:** written.
6. Run the Validation Commands. **Done when:** all pass.

## Acceptance Criteria

- On holiday, no_menu and weekend days, both menu sensors show `lines: []`. On menu days they show the
  menu lines, as before.
- State and all other attributes are unchanged (existing tests untouched and green).
- Bug no longer reproducible; zero regressions.

## Validation Commands

First Validation Command (self-contained repro; fails before the fix, passes after):

```bash
cat > tests/test_zz_repro.py <<'EOF'
from tests.test_holiday_sensor import NEXT, TODAY, _setup
async def test_repro(hass, freezer):
    freezer.move_to("2027-01-01 09:00:00+01:00")
    await _setup(hass)
    assert hass.states.get(TODAY).attributes.get("lines") == []
    assert hass.states.get(NEXT).attributes.get("lines") == []
EOF
.venv/bin/pytest -q -p no:cacheprovider --no-cov tests/test_zz_repro.py; rc=$?; rm tests/test_zz_repro.py; exit $rc
```

Scope (changed code + adjacent):

```bash
PATH="$PWD/.venv/bin:$PATH" pytest -q --no-cov tests/test_sensor.py tests/test_holiday_sensor.py tests/test_card.py
PATH="$PWD/.venv/bin:$PATH" ruff check . && ruff format --check .
```

## Notes

- Venv: install with HA's constraints, or an unpinned `habluetooth` (10.x) breaks the test plugin:
  `uv pip install -r requirements-test.txt -c .venv/lib/python3.14/site-packages/homeassistant/package_constraints.txt`.
- Out of scope: `main`/`side`/`dessert` are also absent without a menu. If Spook flags templates that
  read them, that is a separate ticket.
- After release in HA: check that `sensor.school_menu_next_school_day` has `lines: []` on a day without
  a menu, and that the ignored Spook repairs `template_unknown_attribute_references_01M97X40HJYW9K5WKA8C8RTPZ2_*`
  and `lovelace_unknown_attribute_references_zuhause-fluvy_*` do not come back.
