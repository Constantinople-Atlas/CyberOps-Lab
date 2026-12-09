# Windows File System

## Learning objectives
- Recognise important Windows directories.
- Explain why system and user data are stored in different locations.
- Identify unusual file locations that may deserve review without assuming maliciousness.

## Important directories
- `C:\\Windows`: Windows operating-system files and components.
- `C:\\Users`: user profile folders.
- `C:\\Program Files`: commonly stores installed 64-bit applications.
- `C:\\Program Files (x86)`: commonly stores 32-bit applications on 64-bit Windows.
- `C:\\ProgramData`: shared application data; hidden by default on many installations.
- `%AppData%` / `AppData\\Roaming`: user-specific application settings that may roam in managed environments.
- `AppData\\Local`: user-specific local application data and caches.
- `AppData\\LocalLow`: data for applications running with lower integrity levels.

## Why locations matter
SOC analysts use file paths as context. A program in a standard application directory may be expected, but its path alone does not establish legitimacy. An unfamiliar executable in a public or temporary location may deserve investigation, especially when paired with unusual execution, account or network activity.

## Safe investigation approach
1. Record the full path and filename.
2. Identify the owner and expected application.
3. Check file properties and digital signature using approved tools.
4. Correlate with endpoint alerts, process activity and timestamps.
5. Preserve evidence and follow organisational procedures.

Do not delete or execute an unfamiliar file merely to test it.

## Practical record
WIN-2026-001 — Windows File System Exploration:
- Observed `C:\\Windows`, `C:\\Users`, `C:\\Program Files`, `C:\\Program Files (x86)`.
- `C:\\ProgramData` was initially hidden; enabling Hidden items made it visible.
- User profile contained `AppData` with `Local`, `LocalLow` and `Roaming`.
- `C:\\Users` showed the personal profile, `Public` and `Default`.
- Inspection was read-only; no changes were made.

## Common mistakes
- Assuming every file in a user-writable folder is malicious.
- Assuming a standard-looking path guarantees safety.
- Confusing hidden files with protected or malicious files.

## Knowledge check
1. Where are user profiles commonly stored?
2. What is `ProgramData` generally used for?
3. What are the three common AppData subfolders?
4. Does a file path alone prove a file is malicious?
5. What is a sensible response to an unfamiliar executable in `C:\\Users\\Public`?

## Answer key
1. `C:\\Users`.
2. Shared application data.
3. Local, LocalLow and Roaming.
4. No.
5. Record and investigate its provenance and activity using approved tools; do not run it.

## Completion record
- Recorded knowledge check: 5/5.
