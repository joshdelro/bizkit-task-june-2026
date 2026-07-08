# Explain one fix:
The double booking bug: only checked if the start of the new booking fell inside the existing booking. It missed cases where the new booking started earlier but overlapped on the end. Fixing it to `start_a <= end_b and start_b <= end_a` covers all overlap scenarios.

| start A | end A | start B | end B |
| ------- | ----- | ------- | ----- |
| 7/1     | 8/1   | 6/1     | 8/1   |
| 5/1     | 6/2   | 6/1     | 8/1   |

Old check: `start_b <= start_a <= end_b`
6/1 <= 7/1 <= 8/1   > TRUE (Correctly blocked)
6/1 <= 5/1 <= 8/1   > FALSE	(Wrongly allowed, but end A overlaps)

# Show the failure:
Existing: 2026-06-01 to 2026-08-01 | New (wrongly allowed): 2026-05-01 to 2026-06-02

# AI use:
I used Antigravity's Co-pilot to help me with:
- Setup & Walkthrough to get summary of codebase functions available
- 1st peer-review: 
    checking for missed areas. For example, when adding the maintenance equipment rule, I initially focused on the listing (`/api/equipment`) and creation (`create_booking`), but the AI helped identify that the availability check (`/api/availability`) also needed filtering.
- Manual Test Case Design: Devising simple manual test cases to verify True/False logic for boundary conditions.