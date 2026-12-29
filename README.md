# Rhythmia for Mac

Rhythmia is a free companion for planning workouts and organizing your day. You can use it on its own or pair it with Rhythmia on iPhone over a trusted local network. The main features work without an account or AI service.

## Before you start

This preview is for **Apple silicon Macs running macOS 15 or later**. Check **Apple menu → About This Mac** for your chip and macOS version.

> **Use a fresh profile with sample data.** Avoid replacing a profile from an iPhone JSON backup. Some backups omit built-in exercises, which can leave the Mac exercise library empty. If you have an older Rhythmia database with a program week whose internal ID is `standalone`, avoid opening it in this preview. The week may disappear from its program. The app opens the last active profile automatically. If you are unsure about an existing database, keep your current app and wait for an update.

## Install

1. Open [Releases](https://github.com/nichecodes/rhythmia-mac-releases-/releases) and choose the Mac version you want. Under **Assets**, download **RhythmiaMac.zip**. GitHub’s two **Source code** archives contain repository files only. If there is no app ZIP, a download is not available yet.
2. Double-click the ZIP in Downloads if your browser has not expanded it. Drag the app into **Applications** and open it there.
3. Check the developer and confirm the usual first-launch prompt. If macOS cannot verify the developer or says the app is damaged, stop. Download again from Releases or contact support. Keep Gatekeeper enabled.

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

Pairing is optional. For this preview, use sample profiles on both devices. Review sharing choices before connecting. Changes can transfer automatically.

1. Put both devices on the same trusted Wi-Fi network. Open Rhythmia on each, unlock the iPhone and allow Local Network access on both devices.
2. On Mac, open **Settings → Sync & Pairing**. Scroll to **iPhone Companion & Pairing**. If the host is paused, click **Start Host**. Choose **Pair iPhone with QR Code**.
3. On iPhone, open **Rhythmia → Settings → Mac companion → Scan Mac QR Code**. Allow camera access and scan the code. The code contains private pairing credentials. Never post it or send it to support.
4. Confirm the phone appears on the Mac. If prompted, choose **Review Initial Merge** and check which records will be kept before continuing.
5. Create a sample task on Mac and press **⌘S** to request **Sync Now**. Keep both apps open. Check **Last successful sync** and confirm the task appears once on iPhone. Complete it on the phone, tap **Sync Now** there and check the change on Mac.

Pairing does not require iCloud Drive. Leave Drive disconnected for this test. Health sharing is optional and controlled separately on the phone. **Health & Stats** shows available records. In the Mac’s **Settings → Morning & Health**, review the options before requesting a health update.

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
