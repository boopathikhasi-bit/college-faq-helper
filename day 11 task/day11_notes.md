# Day 11: Agents and Google Antigravity

## Review Checklist
1. Did it change only what I asked?
2. Do I understand each line?
3. Is any key or personal data inside?
4. Is a new package really needed?
5. Does it run and pass tests?

---

## `agent_demo.py` — Line-by-Line Explanation (for a Beginner)

- **Line 3 (`GOAL = 6`)**: Sets the target — 6 study hours needed this week.
- **Lines 6–9 (`def free_hours(day): ...`)**: **The Tool.** Looks up how many free hours are available on a given day in the `timetable` dictionary and returns that number.
- **Lines 12–13 (`plan = {}`, `remaining = GOAL`)**: Creates an empty dictionary to store the study plan and tracks how many hours are still needed (`6`).
- **Lines 14–16 (`for day in ...: if remaining == 0: break`)**: Loops through Monday to Saturday, stopping early if the goal is already met.
- **Line 17 (`free = free_hours(day)`)**: **Uses the tool** to check free hours for that day.
- **Line 18 (`use = min(free, remaining, 2)`)**: **The Plan/Decision step.** Picks the smallest of: available free hours, remaining hours needed, or the daily limit of 2 hours.
- **Lines 19–21 (`if use: ...`)**: If at least 1 hour can be scheduled, adds it to `plan[day]` and subtracts it from `remaining`.
- **Line 22 (`print(...)`)**: Prints the progress for that day.
- **Line 24 (`print("Plan:", plan)`)**: Displays the final dictionary of planned hours.
- **Line 25 (`print("Check:", ...)`)**: **The Check.** Verifies whether `remaining == 0` (`goal met` or `goal NOT met`).
- **Lines 27–32 (`if input("Save this plan? (yes/no) ")...`)**: **Human Approval.** Asks the user for permission before writing `study_plan.txt`. Only saves if the user types `yes`; otherwise prints `Nothing saved. The person decides.`
