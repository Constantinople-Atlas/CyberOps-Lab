# Windows Defender and Security Components

## Learning objectives
- Identify major Windows security components.
- Understand third-party antivirus provider status.
- Report endpoint protection evidence accurately.

## Components
Windows Security is a central interface that displays security areas such as virus and threat protection, firewall and network protection, account protection and device security. Microsoft Defender Antivirus can operate alongside Windows security components, but a registered third-party antivirus provider may become the active antivirus provider.

Other layers include Microsoft Defender Firewall, SmartScreen and other platform protections, depending on Windows edition and configuration.

## Practical record
WIN-2026-004:
- Windows Security showed 360 Total Security as the active antivirus provider and On.
- Microsoft Defender Antivirus was shown as turned off.
- Windows Security displayed "No actions needed" for current threats and protection settings.
- The 360 Total Security dashboard displayed protection status as Enabled.
- The computer was offline; current security intelligence/update freshness was not verified.
- No settings were changed.

## Interpretation
The displayed state is consistent with a third-party antivirus provider being active. It does not prove the product is fully updated or that all threats are detected. Do not describe Defender being off as a compromise without further evidence.

## Knowledge check
1. What does Windows Security provide?
2. Why might Defender Antivirus be off when another provider is active?
3. What did the third-party dashboard display?
4. Was update freshness verified?
5. Does a green status prove complete protection?

## Answer key
1. A central interface for Windows security areas.
2. A compatible third-party antivirus may be registered as the active provider.
3. Enabled.
4. No; the device was offline.
5. No.

## Completion record
- Enhancement knowledge check: 5/5.
