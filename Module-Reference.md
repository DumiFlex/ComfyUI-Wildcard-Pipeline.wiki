# Module Reference

The Wildcard Pipeline engine supports 5 distinct module types that can be chained together.

## 1. wildcard
Performs weighted random selection from a set of options.

**Required fields:** `capture_as`
**JSON example:**
```json
{ "type": "wildcard", "source": "location", "capture_as": "$location" }
```

**Notes:**
- `source` refers to a wildcard filename or ID loaded from the `data/wildcards/` directory.
- Options can also be provided inline within the module configuration.
- Missing weights default to `1.0`.
- If all weights are zero, the engine performs uniform sampling.
- Registered constraints can modify weights or exclude options before sampling occurs.

## 2. fixed
Assigns a constant string value to a variable in the context.

**Required fields:** `value`, `capture_as`
**JSON example:**
```json
{ "type": "fixed", "value": "cinematic shot", "capture_as": "$style" }
```

## 3. combine
Interpolates existing variables into a template string using `$var` syntax.

**Required fields:** `template`, `capture_as`
**JSON example:**
```json
{ "type": "combine", "template": "$location with $lighting", "capture_as": "$scene" }
```

**Notes:**
- `$$` escapes a literal `$`.
- Variables prefixed with `__` are considered internal and are skipped during template resolution.
- If a variable is missing from the context, it remains as-is in the output (e.g., `$unknown` stays `$unknown`).

## 4. constrain
Registers rules that modify the sampling behavior of `wildcard` modules later in the pipeline.

**Required fields:** None (but `source` or `rules` are needed for functionality)
**JSON example:**
```json
{ "type": "constrain", "source": "lighting-weather" }
```

**Notes:**
- This module does NOT capture a variable. It updates the internal context state with rules.
- Rules are applied by subsequent `wildcard` modules whose `capture_as` matches the rule's `target`.
- **Exclusion**: Removes specific values from the sampling pool.
- **Weight Bias**: Multiplies the weight of specific values by a `multiplier`.

**Example rule structure:**
```json
{
  "target": "weather",
  "when_variable": "lighting",
  "when_value": "moonlight",
  "rule_type": "exclusion",
  "values": ["sunny haze"]
}
```

## 5. condition
Conditionally sets a variable based on the value of another variable in the context.

**Required fields:** `variable`, `capture_as`
**JSON example:**
```json
{ 
  "type": "condition", 
  "variable": "$lighting", 
  "if_equals": "moonlight", 
  "value": "dark", 
  "fallback": "bright", 
  "capture_as": "$mood" 
}
```

**Notes:**
- `if_equals`: Condition met if the variable matches the value.
- `unless_equals`: Condition met if the variable does NOT match the value.
- If neither is provided, the condition is met if the variable exists in the context.
- If the condition isn't met, the `fallback` value is used if provided.
