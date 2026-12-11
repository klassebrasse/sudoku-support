# App Store Connect — App Privacy answers (DRAFT)

> Draft, not legal advice. Matches `PRIVACY.draft.md`. Resolve the
> `[CONFIRM]` rows before submitting.

**Do you or your third-party partners collect data from this app?** Yes.

**Tracking:** No for every data type. The app has no ad SDKs, no IDFA and no
App Tracking Transparency prompt.

| Data type (Apple's category) | Collected | Linked to the user | Used for tracking | Purposes | Source in code |
|---|---|---|---|---|---|
| Contact Info — Email Address | Yes | Yes | No | App Functionality | `auth.users.email` via Apple/Google sign-in (`src/services/auth.ts:290`) |
| Contact Info — Name | Yes | Yes | No | App Functionality | Google sign-in only; Supabase stores it in `auth.users` metadata. Not used by the app |
| Identifiers — User ID | Yes | Yes | No | App Functionality | Account ID and username (`profiles`) |
| User Content — Gameplay Content [CONFIRM: or Usage Data — Product Interaction] | Yes | Yes | No | App Functionality | `game_results` backup and leaderboard (`src/services/sync.ts:232`) |
| Identifiers — Device ID [CONFIRM: Apple doesn't say whether a push token counts; declaring it is the cautious choice] | Yes | Yes | No | App Functionality | Expo push token (`push_tokens`) |
| Other Data — Other Data Types [CONFIRM: time zone and app language, used to time and localise notifications] | Yes | Yes | No | App Functionality | `push_tokens.timezone`, `push_tokens.locale` |

**Don't declare:**

- Device-only data (settings, puzzles, local history): it never leaves the
  device unless the user signs in, and then it's covered by Gameplay Content.
- Diagnostics: no crash or performance reporting. The app version and
  platform on each game result belong to the gameplay row. [CONFIRM: or
  add Diagnostics — Other Diagnostic Data]
- IP addresses in Supabase/Expo request logs: used only to serve the request
  and kept briefly (Supabase Free plan: 1 day). [CONFIRM: retention]
- Google's profile picture link: it's a URL, not a photo the user uploads.
  [CONFIRM]

**Other App Store Connect fields**

- Privacy Policy URL: `https://KlasseBrasse.github.io/sudoku-support/privacy.html`
- User Privacy Choices URL (optional):
  `https://KlasseBrasse.github.io/sudoku-support/privacy.html#your-rights`
- Account deletion (Guideline 5.1.1(v)): in the app, under Settings → Account.

**Privacy manifest:** the app repo doesn't define `ios.privacyManifests` in
`app.config.ts`. Open the `PrivacyInfo.xcprivacy` in a built archive and
check that `NSPrivacyTracking` is false and any `NSPrivacyCollectedDataTypes`
match this table.
