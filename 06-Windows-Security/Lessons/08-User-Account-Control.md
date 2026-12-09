# User Account Control (UAC)

## Learning objectives
- Explain UAC and elevation.
- Recognise the purpose of consent prompts.
- Understand UAC limitations.

## How UAC helps
UAC helps prevent unauthorised or accidental administrative changes by prompting for consent or credentials when an action requires elevation. Its behaviour depends on account type and configuration.

The default notification setting is a normal baseline for many desktop systems. "Never notify" reduces an important warning layer, but UAC alone is not a complete security boundary.

## Practical record
WIN-2026-003:
- UAC settings were opened through Start search.
- Notification level was at the Default notification level.
- "Never notify" was not selected.
- No settings were changed.

## SOC relevance
Unexpected elevation prompts, changes to UAC settings, or privileged actions outside normal workflows may deserve review. Correlate with account, process, timestamp and change records.

## Knowledge check
1. What is UAC designed to help manage?
2. What is elevation?
3. Does UAC replace endpoint protection?
4. What was observed in the practical?
5. Does a default UAC setting prove the computer is secure?

## Answer key
1. Consent/credential handling for actions requiring elevated privileges.
2. Running an action with higher privileges.
3. No.
4. Default notification level; Never notify was not selected.
5. No.

## Completion record
- Enhancement knowledge check: 5/5.
