# Rhythmia for Mac

Rhythmia is a free companion for planning workouts and organizing your day. You can use it on its own or pair it with Rhythmia on iPhone over a trusted local network. The main features work without an account or AI service.

## Before you start

This preview is for **Apple silicon Macs running macOS 15 or later**. Check **Apple menu → About This Mac** for your chip and macOS version.

> **Back up your data before you pair, import, or upgrade.** Pairing can transfer records immediately in both directions. Replacing a workspace from a JSON backup can overwrite existing content. Keep the original file and try imports in a separate Mac profile first.

## Install

1. Open [Rhythmia for Mac 1.0 (8)](https://github.com/nichecodes/rhythmia-mac-releases-/releases/tag/v1.0.0-preview.8). Under **Assets**, download **RhythmiaMac.zip**. GitHub’s two **Source code** archives contain repository files only.
2. Double-click the ZIP in Downloads if your browser has not expanded it. Drag the app into **Applications** and open it there.
3. Check that the developer is **ANEESH MALHOTRA** and confirm the usual first-launch prompt. If macOS cannot verify the developer or says the app is damaged, stop. Download again from Releases or contact support. Keep Gatekeeper enabled.

To verify a download yourself, keep the original ZIP and download **RhythmiaMac.zip.sha256** to the same folder. In Terminal, run the following from that folder. The expected result is `RhythmiaMac.zip: OK`.

```sh
shasum -a 256 -c RhythmiaMac.zip.sha256
```

## First five minutes

Rhythmia creates a local profile on first launch. Open **Settings** with **⌘,** and choose **Profiles & Data** to check the active profile. Each profile has its own database. You can create a separate profile for testing.

**Try a task.** Open **TODOs & Goals → New Task**, enter “Pack gym bag” and click **Save**. Use **Today** to see your plan or **⌘K** for Quick Capture. Calendar and Reminders access are optional.

**Build a workout.**

1. Open **Workout Planner → New Program**. Enter a name, enable **Create Week 1** and click **Create Program**.
2. Select the week. In the days column, click **+ → Add Workout Day**, enter a title and choose **Add Day**.
3. Select the day and choose **Add Section**. Create a section, then choose **Add Exercise** on that section. Pick an exercise and review its sets and targets.
4. Return to the week to check the saved plan. Browse **Exercise Database** for movement instructions or **Flows & Skills** for skill progressions.

## Pair your iPhone

Pairing is optional and requires the Rhythmia iPhone app with **Mac companion** in Settings. If you only want to try the Mac app, skip this section. You can plan workouts and tasks without the phone.

The QR code connects to the active Mac profile. Check **Profiles & Data** before generating it. An iPhone workout profile sets training goals and does not isolate your other records. For a test with sample data, use a phone that contains only sample data. If both devices have independent copies of the same old backup, avoid pairing them until you have checked for duplicate workouts.

1. Put both devices on the same trusted Wi-Fi network. Open Rhythmia on each, unlock the iPhone and allow Local Network access on both devices.
2. On Mac, open **Settings → Sync & Pairing**. Scroll to **iPhone Companion & Pairing**. If the host is paused, click **Start Host**. Choose **Pair iPhone with QR Code**.
3. On iPhone, open **Rhythmia → Settings → Mac companion → Scan Mac QR Code**. Allow camera access and scan the code. The code contains private pairing credentials. Never post it or send it to support.
4. Confirm the phone appears on the Mac. On iPhone, use **Review Initial Merge** if offered. Some records may already have transferred. Review conflicts on either device. On Mac, check **Paired Devices → Local sharing** for that phone.
5. Create a sample task on Mac and press **⌘S** to request **Sync Now**. Keep both apps open. If **Automatic sync** is off on iPhone, tap **Sync Now** there too. Check **Last successful sync** and confirm the task appears once on iPhone. Complete it on the phone, tap **Sync Now** there and check the change on Mac.

Pairing does not require iCloud Drive. Leave Drive disconnected for this test. Health sharing is optional and controlled separately on the phone. **Health & Stats** shows available records. In the Mac’s **Settings → Morning & Health**, review the options before requesting a health update.

## Importing an older backup

1. In **Settings → Profiles & Data**, create a new profile and make it active.
2. In **Workout Planner**, open the **…** menu for **More workout actions**. Choose **Import or export a plan… → Import JSON → Load .json File…**.
3. Choose your backup and confirm the active profile before pressing **Import into Workspace**. A full backup replaces the workspace.
4. After import, verify the exercise library, program weeks and completed workouts before pairing.

A plain iPhone backup can omit built-in exercises. This version restores the defaults and keeps customizations and hidden entries. An older JSON file that omitted deleted defaults without recording them as hidden can make those exercises visible again.

If a legacy program used the internal week ID `standalone`, reopening the profile assigns that week a new ID and keeps its workout history. Ordinary one-off workouts remain separate. A history made up entirely of one-off workouts may contribute to all-time totals without appearing in the summary day picker.

## Privacy and backups

- **Back up before changes.** In **Settings → Profiles & Data**, select the right profile and click **Back up active database**. Save the file privately outside shared or cloud-synced folders. It may include journal entries, health details and old sync batches. A sync operation is not a backup.
- **Optional coaching.** Open **AI Coach & Harness** to review the selected provider and sharing settings. Local Ollama requires an installed model. Codex requires a separate installation and ChatGPT sign-in, and sends requests to OpenAI. Check text and attachments before sending. Third-party services may have their own fees.
- **Stop sharing.** On iPhone, use **Settings → Mac companion → Forget Mac**. On Mac, remove the phone in **Settings → Sync & Pairing**. Previously transferred copies remain on each device.

## Troubleshooting and updates

| Problem | What to try |
| --- | --- |
| The phone cannot find the Mac | Confirm the Mac says **Hosting**, both apps are open and Local Network access is allowed. Guest Wi-Fi may block connections between devices. Generate a fresh QR code if pairing expired. |
| Changes are pending | Check the selected profile. Unlock the phone and tap **Sync Now** there. If you see **Resolve Conflicts** on Mac, compare both versions before choosing which to keep. |
| The app still runs after closing its window | Click the Dock icon to reopen the window. Use **⌘Q** to quit the app and stop the local host. |
| You need to update | Back up the active profile, read the new release notes, quit with **⌘Q**, and replace the app in Applications with the newer download. Keep your backup until the new version and sync are verified. |

For help, use the [Rhythmia support contact](https://sites.google.com/view/rhythmia-app/home). Include your Mac model, macOS version, app build and steps to reproduce the problem. Omit personal records, screenshots of private content, pairing credentials and database files.
