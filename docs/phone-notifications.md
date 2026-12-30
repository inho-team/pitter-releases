# Send notifications to the phone app

The Pitter server sends notifications directly to Apple (APNs) or Google (FCM). Create keys only for the platforms you use. Store the keys on each sending computer. Review [what the providers receive](#what-apple-and-google-can-see) before enabling alerts.

Do not send the keys to anyone or post them in an issue. Anyone who has a key can send notifications to this app.

## Where to put the keys

Create a `push-keys` folder inside the data folder of the computer running the Pitter server. Use `~/Library/Application Support/Pitter/push-keys` on macOS or `%APPDATA%\Pitter\push-keys` on Windows. Windows x64 hosting is available starting with v0.6.0. Configure each sending server separately. Computer sync does not transfer keys or phone registrations.

| File | Contents |
| --- | --- |
| `AuthKey_<key ID>.p8` | The file from Apple, as is. Do not rename it |
| `apple-team.txt` | One line with the 10-character ID of the Apple team that signed the app |
| `firebase.json` | The Firebase service account key. Rename the file you downloaded |

The next notification uses them. You do not need to restart the server.

## iPhone and iPad

1. In [Keys on Apple Developer](https://developer.apple.com/account/resources/authkeys/list), create a new key and turn on **Apple Push Notifications service (APNs)**. Select both the Sandbox and Production environments.
2. Download the `.p8` file. You can only download it once, so create a new key if you lose it.
3. Put the file in `push-keys` and write the team ID in `apple-team.txt` in the same folder. The team ID is under Membership details in your developer account.

The team that signed the app and the team that created the key must be the same.

## Android

The key must come from the Firebase project that the installed app was built with. A key from another project cannot send notifications to that app.

In the [Firebase console](https://console.firebase.google.com/), open that project. Under **Service accounts** in the project settings, create a new private key and save it as `push-keys/firebase.json`.

## Turn it on and check

On the phone, turn on **More → Settings → Notifications** and choose **Send a test notification**. Which events to announce and the quiet hours are shared with the computer's settings. If a notification could not be sent, the reason is in the Pitter log on the computer.

## What Apple and Google can see

Apple or Google can read the title and body of native notifications. Choose **Lock screen previews** under Settings → Notifications. This shared setting controls what Pitter sends to all phones and web push subscriptions. Your device's lock screen settings control whether it displays previews.

- **Minimal** keeps the generic message and, for session events, the bot name when available.
- **Summary (default)** adds the project and branch (or a conversation title or bot name), the agent, and one line of the result or question. Workflow failures include the workflow name and the first line of the error. The preview is limited to 200 characters.
- **Detail** allows up to three lines and 300 characters for the preview. Titles are limited to 120 characters at every level.

The server removes recognized credentials, contact details, URLs, absolute paths, fenced code and diff lines before sending. Automatic filtering cannot identify every sensitive phrase. Choose Minimal for confidential work. Approval notifications always use generic wording and an opaque request ID. Commands, diffs, file lists and decision tokens from approvals are never included. Routing data contains identifiers and an optional question revision, without preview text.

iOS groups sessions by worktree. Android keeps the newest notification of each kind in a worktree and offers separate channels for questions, completions, failures and approvals. Tapping opens the latest represented conversation. If the server supplied a question or turn ID, the app opens that question or locates the result in the loaded conversation.

## Answer a chat notification

Tap a notification that asks for your attention. The paired app opens that conversation’s current question or approval and reads its details from the computer. Check the request before choosing an option. The phone requires face, fingerprint or passcode verification for approval decisions, even when the app lock is off. A phone without a screen lock cannot submit these decisions from the notification screen.

The app posts the displayed item ID and revision to the paired computer. A changed or completed request is refused. If the connection drops before confirmation, check the conversation before trying again. The app never resends the reply automatically. For terminal sessions, open the conversation and use its terminal.

## Assistant reminders

Summary and Detail can show a Pitter event count, an upcoming event’s start time, or a count of unanswered requests, stalled sessions, or unassigned tickets. Daily briefings count all Pitter events for the day. Minimal hides counts and times. Calendar and mail totals, event titles, and free-form workflow messages stay out of push previews.

## Approvals

An approval notification contains a generic localized message, a category and an opaque request ID. The server keeps the command, recipient, diff, file names, question, digest and decision token off the notification. Open Pitter on an unlocked phone to see the target and impact. The desktop also shows pending requests when push is disabled.

On iOS, the notification actions require authentication. A workflow Git push or a checked worktree cleanup supports **Approve once**. For external actions and unstructured assistant tools, **Review request** opens the preview before the decision. Android opens the same preview in the foreground. Decisions are never saved in the offline outbox. If the device loses its connection, reopen the request to check its status.

A request expires after ten minutes. If the target changes, review a new request. Approval authorizes one attempt. The conversation or workflow shows the actual result.
