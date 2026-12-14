# Staff Mobile App

Target platforms: Android and iOS.

Responsibilities:
- employee sign-in and device enrollment;
- clear attendance status and last synchronization time;
- optional assisted/manual check-in fallback when automatic signals are unavailable;
- display personal attendance history and correction requests.

Constraints:
- Background execution and Wi-Fi metadata access must be validated separately on Android and iOS.
- Do not claim that the app can continuously scan Wi-Fi or always run in the background.
- Do not use a device MAC address as the employee identity.
- Request only permissions required for a documented feature.
- The app must explain when an attendance event is pending, confirmed, or requires review.

No mobile application code has been generated yet. The Flutter direction is proposed and awaits validation.
