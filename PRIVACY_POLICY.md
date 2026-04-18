# SplitShare Privacy Policy

**Effective date:** 2026-04-18
**Last updated:** 2026-04-18

SplitShare is a personal expense-splitting app. This policy explains,
in plain language, what data the app handles, where it goes, and what
we do (or don't do) with it.

## The short version

- **We do not operate any server.** SplitShare has no backend.
- All your data (profile, friends, groups, transactions, settlements,
  receipts, activity log) is stored **only** on your device and in a
  **private GitHub repository that you create and own**.
- Every byte written to your GitHub repo is **AES-256-GCM encrypted** on
  your device before upload.
- We never collect, transmit, sell, or share your data with anyone —
  because there's nowhere for us to collect it to.
- The only optional exception is the in-app Feedback form, which is
  explicit and opt-in (see "Feedback" below).

## What the app stores and where

| Data | Storage location | Encryption |
|---|---|---|
| Your profile (name, avatar color, hashed password) | Your private GitHub repo + local SwiftData cache | AES-256-GCM in transit + at rest on GitHub; Keychain-wrapped on device |
| Friends' profiles | Same as above | Same |
| Groups | Same as above | Same |
| Transactions (expenses, splits, bill items, tax/tip) | Same as above | Same |
| Settlements | Same as above | Same |
| Receipts (if you attach photos) | Same as above | Same |
| Recurring expenses | Same as above | Same |
| Activity log | Same as above | Same |
| GitHub Personal Access Token | iOS Keychain with `kSecAttrAccessibleWhenUnlockedThisDeviceOnly` | AES-256-GCM wrap + Keychain hardware encryption |
| Session authentication timestamp | iOS Keychain, same protection | Same |

Your GitHub repository is set to **private** during onboarding. Access
requires both the GitHub account and the fine-grained Personal Access
Token. We recommend giving the token the minimum scopes the app needs
(Contents: Read and write, Metadata: Read-only, scoped to the one repo).

## What the app does not do

- **No analytics.** We do not send any behavioural telemetry.
- **No crash reporting services.** No Crashlytics, no Sentry, no
  third-party SDKs of any kind.
- **No advertising.** No ad networks, no ad SDKs.
- **No tracking.** We do not track you across apps or websites.
  App Tracking Transparency is not triggered because we track nothing.
- **No account system run by us.** You do not create an account with
  SplitShare. You authenticate into a GitHub repo you own.
- **No email list.** We have no way to email you.
- **No data sharing with third parties.** There are no third parties.

## Network destinations

When the app talks to the network, it talks to exactly one endpoint:

- `https://api.github.com` — the GitHub REST API, used to read and
  write files in your private repository. Standard HTTPS, Apple's
  `URLSession`. No other network destinations.

Plus two optional user-initiated destinations:

- `https://github.com/login` and `https://github.com/settings/...` —
  opens in your browser (not in-app) when you tap tutorial buttons,
  so you can create an account and token on GitHub.
- `https://github.com/Divy2000/SplitShare_Feedback` — opens in your
  browser when you tap "Send feedback" and confirm. Only sends the
  text you typed plus the app and iOS version (see "Feedback" below).

## Feedback

If you tap **More → Help → Send feedback**:

1. A sheet appears where you type a title and details.
2. You see exactly what will be sent: your typed text plus
   `App: SplitShare X.X (Y), iOS: X.X, Device: iPhone`.
3. Tapping the submit button opens your browser on a prefilled
   GitHub "New Issue" page on the public `SplitShare_Feedback` repo.
4. Nothing is sent until you press "Submit new issue" on GitHub's page.

Your GitHub token, repo name, transactions, balances, and profile are
never sent to the Feedback repo.

## Permissions the app may request

- **Camera** (optional, currently disabled in the UI) — would be used
  only for scanning receipt photos locally on-device. Photos never
  leave the device unattached to a transaction in your private repo.
- **Photo library** (optional) — used if you choose to pick a receipt
  from your library. Same as above.
- **Face ID / passcode** (future feature) — local biometric unlock.
  Face ID data never leaves the device (Apple's platform guarantee).

## Children's privacy

SplitShare is a utility app for personal finance splitting between
adults. It is not directed at children under 13. We do not knowingly
collect any personal information from anyone of any age, because we
do not collect personal information at all.

## Your rights

Because all your data lives in a GitHub repository you own, you have
complete control:

- **Access** — browse your data at `github.com/your-username/splitshare-data`.
- **Export** — the app has CSV and PDF export built in (Settings →
  Export data), and you can always `git clone` your own repo.
- **Deletion** — delete individual files via the GitHub web UI, or
  delete the entire repository to wipe everything. The app also has
  full delete flows (swipe to delete anywhere, Reset local cache, Sign
  out).
- **Portability** — the JSON schemas are documented in the repo's
  auto-generated `README.md`.

## Changes to this policy

If this policy materially changes, we will bump the "Last updated"
date above. Since we do not collect any data, there is no user base
to notify — but since the app is open source, every change is visible
in the git history of the repository you installed from.

## Contact

Questions about this policy, or bugs to report:
- Open an issue: <https://github.com/Divy2000/SplitShare_Feedback/issues/new>
- Or use the in-app **More → Help → Send feedback** flow.

SplitShare is developed by an individual and is not incorporated.
