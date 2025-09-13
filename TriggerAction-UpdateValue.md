# Update Value

## Description

Update value is a [[Trigger Action|TriggerActions]] for updating the payload of one or more stored [[Values|Values]] (global or per-user) to a composition of one or more of the following:
* [[Placeholders|Placeholders]]
* [[Values|Values]]
* Primitive Data
* [[Math Expressions|MathExpressions]]

## Fields

* Values to update
  * List of `Values` to be update
* Select the user to update for this per-user `Value`
  * Only shows up if updating per-user `Values`
  * Designates which user's `Value` to update
  * May be assigned "SENDER", "EVERYONE", "CHATTERS", or a `Placeholder`
* Select action to perform for this per-user `Value`
  * Only shows up if updating per-user `Values`
  * Allows the per-user `Values` to be updated or deleted
* New value
  * String to be stored in the `Value`
  * May include `Placeholders`, `Values`, Literal Values, and/or `Math Expressions`
* Interpret arithmetic operations (AKA maths)
  * Boolean value determining whether `New Value` should be run through math.js:evaluate() before it is assigned to the `Value`