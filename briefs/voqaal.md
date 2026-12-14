# Mission: test Voqaal (AI voice typing) as a real new user

Follow every rule and tool in AGENT_BRIEF.md (screens, gestures, typing,
report format). This brief only adds what is specific to Voqaal.

## Context
- Voqaal turns speech into clean text. The test phones have no microphone
  input, so do NOT judge speech recognition itself.
- The backend server is NOT reachable from this phone. "Sign in", "Create an
  account" and "Try the demo" are expected to fail with a network error.
  Check once that the error is clear and polite, report it if it is not,
  then continue with **Use offline**.

## Goals (in this order)
1. On the first screen, try Sign in once with your persona's test e-mail.
   Note what the error says. Then tap **Use offline**.
2. Go through onboarding (if shown). Note any step that is confusing, cut off,
   untranslated or impossible to finish.
3. On the Dictation / Studio screen: type a sample sentence such as
   "um so i think we should uh ship the release tomorrow" into the input,
   run it, and check the cleaned output is readable and not hidden behind
   the bottom tab bar.
4. Visit every tab and the side menu (My Voice, Notes, Settings, Plans...).
   Look for overlapping text, buttons under system bars, dead buttons,
   untranslated strings and layout breaks at your text size.
5. Relaunch the app once and check your offline work and settings survived.

## Report
Rank findings: blocker, major, minor. One finding per issue, with the
screenshot numbers that show it.
