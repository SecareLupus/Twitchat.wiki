Documentation for math.js: <https://mathjs.org/docs/reference/functions.html>

Here’s exactly how the “Update a Value” action does arithmetic:

* Engine: Uses mathjs’ evaluate (external library), not a bespoke parser.
  * References: Twitchat/src_front/store/values/storeValues.ts:10 and Twitchat/src_front/utils/triggers/TriggerActionHandler.ts:9
* Toggle: The “Interpret arithmetic” switch controls whether mathjs runs on the New Value field.
  * UI param: Twitchat/src_front/components/params/contents/triggers/entries/TriggerActionValueEntry.vue:50
* Evaluation rule: If evaluation yields a number, it replaces your input with that numeric result (as a string). If it fails or yields non‑numeric, your original text is kept.
  * Implementation: Twitchat/src_front/store/values/storeValues.ts:82

Supported Operations (mathjs basics)

* Operators: +, -, *, /, % (modulo), ^ (power)
* Grouping: Parentheses (...)
* Numbers: Integers, decimals, scientific notation (e.g., 1e3)
* Functions: Common math functions like abs(x), round(x), floor(x), ceil(x), min(a,b,...), max(...), sqrt(x), pow(x,y), sin, cos, tan, log, exp, random(), randomInt(a,b), etc.
  * Because it calls evaluate directly, standard mathjs built‑ins are available.

General Syntax

* Expression string after placeholders are resolved; example formats:
  * Basic: 2 + 3 * 4
  * With placeholders: {VALUE_SCORE} + 1
  * Functions: round({VALUE_TEMP} * 9/5 + 32), min({VALUE_X}, 100)
  * Random: randomInt(1, 100)
* Decimal separator: Use . (dot), not comma.

Placeholders

* You can incorporate values and counters directly:
  * Value: {VALUE_<PLACEHOLDER>} (e.g., {VALUE_SCORE})
  * Counter: {COUNTER_VALUE_<PLACEHOLDER>}
* Placeholders are replaced before arithmetic runs.

Edge Cases & Notes

* Exact “e” literal: Explicitly ignored to avoid auto‑converting to Euler’s constant (it doesn’t evaluate when the whole input is just e).
  * Code: Twitchat/src_front/store/values/storeValues.ts:84
* Non‑numeric results: If the evaluated result is not a number, the app keeps your original text (no replacement).
* Turning arithmetic off: If you want to store the expression text verbatim (e.g., 2+2 or e), disable “Interpret arithmetic”.