# Daily Nine — Privacy Policy (DRAFT)

> **Draft, not legal advice.** Written from what the app's code does
> (`klassebrasse/sudoku-app`) and the owner's answers. Review before
> publishing and resolve every `[CONFIRM: …]` marker. The HTML version is
> `privacy.draft.html`; once reviewed it replaces `privacy.html`.

**Effective date:** [CONFIRM: the date you publish, e.g. 11 December 2026]

Daily Nine is a Sudoku app for iPhone and iPad. It works offline, and an
account is optional. If you don't sign in, your games and settings stay on
your device and nothing about them is sent to me.

## 1. Who I am, and how to contact me

Daily Nine is made by **Anton Klasson**, a private individual based in
Sweden. I decide how the personal data described here is used (I am the
"controller" under the EU's General Data Protection Regulation, GDPR).

Contact: **[anton@bor.se](mailto:anton@bor.se)**. Use this address for any
question about this policy and to use your rights (section 7).

## 2. What I collect

### Stored only on your device

- Your current puzzles: the board, notes, elapsed time, difficulty and hints
  used.
- Your game history and statistics, including your daily streak.
- Your settings, such as timer, haptics, sound, theme, language and input
  preferences.
- Downloaded daily puzzles.
- If you sign in: your sign-in session (in your device's secure storage, the
  Keychain) and a copy of your username, so the app works offline.

This data stays on your device. If you sign in, your game results are also
backed up, as described below.

### What you give me (only if you sign in)

- **Your email address**, shared by Apple or Google when you sign in. With
  Sign in with Apple you can hide your real address; Apple then gives me a
  relay address instead.
- **The username you choose.**
- **Your notification choices:** whether the daily reminder and
  announcements are on.

### What is collected automatically (only if you sign in)

- **An account identifier.**
- **Your game results.** For each game: the mode (daily or free play),
  difficulty, which daily puzzle it was, whether you completed it, your time,
  mistakes, hints and notes used, number of moves, when it started and
  finished, and the app version and platform it was played on. Games you
  played before signing in are backed up too when you sign in.
- **If you turn on notifications:** a push token for your device, its
  platform, its time zone and your app language. I also keep a log of the
  notifications sent to you: which kind, when, and whether it was delivered.

### What I get from others

- **Apple or Google**, when you sign in, send a sign-in token with your
  account identifier at that provider and your email address. **Google also
  includes your name and profile picture link.** The app doesn't use or show
  them, but they are stored with your account by the sign-in service
  (Supabase).

### Technical information from internet requests

The app connects to the internet to download daily puzzles, check for app
updates, sign in and back up your games. Like any internet request, these
include technical information such as your IP address and app version. The
service providers in section 4 log this for security and operations. The
sign-in service also records sign-in events, including the IP address.
[CONFIRM: how long Supabase keeps request logs on your plan (Free plan: 1
day), how long it keeps the auth audit log, and Expo's log retention]

### What I don't collect

The app doesn't ask for your contacts, location, photos, camera or
microphone. It has no analytics, crash reporting or advertising, and doesn't
use advertising identifiers or track you across other apps and websites.

## 3. Why I use it

| Purpose | Data | Legal basis under GDPR |
|---|---|---|
| Your account, backup, and restoring your games on another device | Email, account identifier, username, game results | Performing our agreement with you (Art. 6(1)(b)) [CONFIRM] |
| The daily leaderboard | Username, your daily puzzle results | Performing our agreement with you (Art. 6(1)(b)) [CONFIRM: or consent, Art. 6(1)(a)] |
| The daily reminder and announcements, at a sensible local time, in your language, with your current streak | Push token, platform, time zone, language, notification choices, game results | Your consent, which you give by turning notifications on (Art. 6(1)(a)) [CONFIRM] |
| Making sure no notification is sent twice, and removing tokens for devices that no longer accept notifications | Notification log | Legitimate interests: running the service reliably (Art. 6(1)(f)) [CONFIRM] |
| Security and operating the service | IP address and other technical log data | Legitimate interests: keeping the service secure (Art. 6(1)(f)) [CONFIRM] |
| Name and profile picture link from Google | Kept as received from Google at sign-in; not used | [CONFIRM: legal basis for keeping data the app doesn't use — a reviewer may advise not storing it (data minimisation)] |

I don't sell your information, use it for advertising, or make automated
decisions about you that have legal or similarly significant effects.

## 4. Who I share it with

**Service providers that process data on my behalf:**

- **Supabase** — the backend: database, sign-in and server functions. Stores
  everything listed under "only if you sign in" above. Hosted in Frankfurt,
  Germany (AWS `eu-central-1`).
- **Expo** (650 Industries, Inc., USA) — delivers push notifications to
  Apple, and delivers app updates. Receives your push token and the
  notification text (which may include your streak), and for update checks
  your IP address and app version.

**Providers that handle data under their own privacy policies:**

- **Apple** — Sign in with Apple, Apple Push Notification service, and the
  App Store.
- **Google** — Sign in with Google.

**Other players:** if you're signed in, your first completed attempt at each
day's daily puzzle appears on that day's leaderboard, showing your username,
time, mistakes and hints used. The leaderboard is visible to everyone who uses
the app, including people who aren't signed in. Your email address and account
identifier are never shown.

## 5. Cookies and similar technologies

The app uses no cookies and no tracking technologies. It stores data on your
device only so that it works; all of it is strictly necessary for the
features you use:

| On-device storage | Purpose |
|---|---|
| `sudoku-game-state`, `sudoku-daily-game` | The puzzle you're playing |
| `game_results` (SQLite database) | Your game history and statistics |
| `sudoku-settings` | Your settings |
| `sudoku-profile` | A copy of your username (signed in only) |
| `sudoku-sync-state` | Which games are already backed up |
| `sudoku-daily-puzzle-cache` | Downloaded daily puzzles |
| `sudoku-push-state` | Notification state and your device's push token |
| `sudoku-puzzle-stock` | Ready-made puzzles, so a new game starts instantly |
| `sudoku-daily-progress`, `sudoku-migrations` | Internal: upgrading data from older app versions |
| Keychain | Your sign-in session |

This website uses no cookies or scripts. It is hosted on GitHub Pages, which
logs visitors' IP addresses for security. [CONFIRM: keep or remove this
sentence]

## 6. How long I keep it

- **On your device:** until you delete it in the app, clear the app's data or
  uninstall the app.
- **On the server:** for as long as your account exists. When you delete your
  account, your account, username, game results, push tokens, notification
  choices and notification log are deleted from the database straight away.
  The backend has no automatic backups, so no backup copy remains.
  [CONFIRM: re-check this if you move to a paid Supabase plan, which keeps
  daily backups]
- **Push token:** removed when you sign out, or when Apple reports that your
  device no longer accepts notifications from the app.
- **Notification log:** for as long as your account exists. [CONFIRM: or set
  a fixed period, e.g. 90 days — there is no automatic cleanup today]
- **Technical logs:** [CONFIRM: retention periods, see section 2]
- **Emails you send me:** [CONFIRM: how long you keep support emails]

## 7. Your rights

You have the right to:

- **access** the personal data I hold about you, and get a copy;
- **correct** it if it's wrong;
- **delete** it;
- **restrict** how I use it;
- **receive it in a portable format** (data portability);
- **object** to uses based on legitimate interests;
- **withdraw your consent** at any time, without affecting what happened
  before.

**In the app (Settings → Account and Settings → Notifications):**

- **Delete your account.** This deletes all your data from the server. The
  app then offers to delete the games stored on your device too.
- **Export your data.** Shares your profile and game history stored on the
  device as a file. If you're signed in, this includes the games backed up
  from your other devices.
- **Change your username.**
- **Sign out.** Ends your session on that device and removes its push token
  from the server. Your games stay on the device.
- **Turn notifications off** — the daily reminder and announcements
  separately, or all notifications in your device's settings.

For anything else, including a copy of everything stored on the server, email
[anton@bor.se](mailto:anton@bor.se). I'll reply within one month.

You can also complain to a data protection authority. In Sweden that is
Integritetsskyddsmyndigheten (IMY, [imy.se](https://www.imy.se)); you can
also contact the authority where you live or work.

I offer these rights to every user, wherever you live. [CONFIRM]

## 8. International transfers

The database is in the EU (Frankfurt, Germany). Expo, Apple and Google are
based in the United States, so data they handle (section 4) may be
transferred there. [CONFIRM: the safeguard for each transfer, for example
the provider's certification under the EU–US Data Privacy Framework, or
Standard Contractual Clauses in its data processing agreement]

## 9. Security

- Your sign-in session is kept in your device's secure storage (Keychain).
- All communication with the backend is encrypted in transit (HTTPS).
- Each sign-in uses a one-time code, so a stolen sign-in token can't be
  reused.
- On the server, access rules make sure each account can read only its own
  data. Only the leaderboard information in section 4 is visible to others.

No system is perfectly secure, but these measures are in place to protect
your information.

## 10. Children

Daily Nine is a general-audience puzzle game and is not directed at children
under 13. I don't knowingly collect personal information from children under
13. If you believe a child under 13 has created an account, email me and I
will delete it.

## 11. Changes to this policy

If I change this policy, I'll post the new version on this page and update
the effective date at the top.

---

## Open items for the reviewer

1. Effective date.
2. Supabase request-log and auth-audit-log retention; Expo log retention.
3. Legal basis for each purpose in section 3 (all are suggestions).
4. Legal basis for keeping Google's name and profile picture link, or
   whether to stop storing them.
5. Whether to keep the GitHub Pages sentence.
6. Backups: re-check if the Supabase plan changes.
7. Retention period for the notification log.
8. Retention of support emails.
9. Offering GDPR rights to all users worldwide.
10. Transfer safeguards for Expo, Apple and Google (US).
11. Which other laws apply for a worldwide release (for example California's
    CCPA/CPRA, which applies only to businesses above its thresholds) — not
    drafted here.
