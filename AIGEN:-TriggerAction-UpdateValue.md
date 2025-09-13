Purpose

Update one or more stored Values (global or per‑user), optionally interpreting the new text as an arithmetic expression.

Key Fields

* values: array of Value IDs to update.
* newValue: string to store; can include placeholders and math.
* interpretMaths: boolean to run math evaluation (defaults true).
* valueUserSources: per‑Value targeting mode (SENDER, EVERYONE, CHATTERS, or a placeholder that resolves to user(s)).
* userAction: per‑Value per‑user entry action: update or delete.

Targeting Users

* SENDER: applies to the user who triggered the action.
* EVERYONE: iterates all existing per‑user entries.
* CHATTERS: iterates current chatters (online or active in the last 10 minutes).
* Placeholder: resolves user(s) from a placeholder value.

Placeholders

* Supported in newValue, including other values/counters: {VALUE_<KEY>}, {COUNTER_VALUE_<KEY>}, plus event placeholders. They’re resolved before math.

Arithmetic

* If interpretMaths is true, evaluates the final text via mathjs. If it evaluates to a number, that numeric result (as a string) is stored; otherwise the original text is kept. Special case: a literal e is not auto‑evaluated.

Behavior

* Per‑user: updates or deletes per selected mode; supports mapping different actions per Value.
* Global value: directly sets the value.
* Skips updates to disabled Values for non‑premium users.
* Emits a VALUE_UPDATE message; non‑per‑user updates also notify overlays to refresh labels.

Where Implemented

* Data model: Twitchat/src_front/types/TriggerActionDataTypes.ts:1198
* Handler logic: Twitchat/src_front/utils/triggers/TriggerActionHandler.ts:2560
* Math evaluation: Twitchat/src_front/store/values/storeValues.ts:82 (mathjs import at :10)
* UI params (including “Interpret arithmetic”): Twitchat/src_front/components/params/contents/triggers/entries/TriggerActionValueEntry.vue:50
* User source constants: Twitchat/src_front/types/TriggerActionDataTypes.ts:1756