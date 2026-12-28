# A ringtone for each contact — Patchmanager patch for Sailfish OS

Choose the ringtone of a contact directly in the contact card: a Jolla tone, a file from your Music folder, or silent.

**This is not a new application.** The patch only modifies programs that come with the phone: the **contact card** (People app) and the **Phone** app. Nothing new appears in the app grid, no package or service is added, and your contacts are not modified.

Tested only on the **Jolla Phone (2026)** with **Sailfish OS 5.2.0.22**. It applies unchanged to **5.2.0.23**, which my phone runs now.

![Contact card with its ringtone, choice of the ringtone, and files of the Music folder](screenshots/overview.png)

From left to right: the Ringtone line in the contact card, the choice of the ringtone, and the Music folder. The contact and the files are made up.

## What it adds

| | Stock | With this patch |
|---|---|---|
| Contact card | no ringtone setting | a **Ringtone** line, above "Activity" |
| Incoming call | one ringtone for each SIM card | the ringtone of the contact if you chose one, otherwise the usual one |
| Silent contact | not possible | no sound and no vibration for this contact, the call is still shown |

## Choosing a ringtone

Open a contact and tap **Ringtone**. The list offers:

- **Usual ringtone**: the one of the phone's sound settings. It stays at the top of the screen, so you can go back with one tap.
- **Choose a file from Music**: browse your Music folder and its subfolders (mp3, ogg, oga, opus, wav, flac, m4a, aac).
- **Silent (no sound, no vibration)**.
- **Jolla tones**: the tones that come with the phone.

Tap a ringtone to listen to it, tap it again to stop. "Usual ringtone" is played like a real call, with the vibration. Nothing changes until you tap **Save**; **Cancel** keeps the previous choice.

The line is shown for saved contacts that have a phone number.

## Behaviour in detail

**When a call comes in**

| Situation | What you hear |
|---|---|
| The contact has a ringtone | that ringtone, whichever of the contact's numbers is used |
| The contact has no ringtone | the usual ringtone |
| The contact is set to silent | nothing, no vibration; the call is shown on the screen |
| The file was deleted or moved, or the memory card is out | the usual ringtone, so that a call is never missed |
| Unknown or hidden number | the usual ringtone |

**What stays as in stock**

- The contact's ringtone uses the same ring event as the usual one, so the ring volume, the vibration and the silent mode of the phone apply to it.
- *Do not disturb* decides first whether the phone rings. A ringtone chosen for a contact does not bypass it.
- With two SIM cards, the contact's ringtone replaces the ringtone of either card. If the ringtone of the second card is turned off, its calls stay silent.
- With a Bluetooth headset connected, the phone rings on its own speaker. That is how Sailfish OS works, and the patch does not change it.

**Which contact is calling**

- The choice is linked to the contact, not to one number. If you add or change a number, the new one is taken into account.
- If the Phone app has not identified the contact yet when it starts to ring, the last 9 digits of the number are compared, so `+33 6…` and `06…` are the same.

**Where the choice is stored**

- On the phone only (dconf key `/org/nemomobile/contacts/contact_ringtones`), not in the contact. A contact sync neither sends it nor erases it.
- The apps get no new permission: their sandbox is unchanged.

## How it works

The patch touches two QML files, without any binary:

- `/usr/lib64/qt5/qml/Sailfish/Contacts/ContactCard.qml`: the Ringtone line and the screen to choose it.
- `/usr/share/voicecall-ui-jolla/AppVoiceCallManager.qml`: the Phone app already asks for the ringtone with `playRingtone()`, which accepts a file (used for the second SIM card). The patch looks up the contact's choice, checks that the file exists, and passes it there.

## Install

1. Install [Patchmanager](https://openrepos.net/content/patchmanager/patchmanager) 3.x.
2. As root, copy the `patch` folder to `/usr/share/patchmanager/patches/bigbob.fun-contact-ringtone/` (it must contain `patch.json` and `unified_diff.patch`).

   In a terminal on the phone, open a root shell with `devel-su`, then:

   ```
   mkdir -p /usr/share/patchmanager/patches/bigbob.fun-contact-ringtone && cd /usr/share/patchmanager/patches/bigbob.fun-contact-ringtone
   curl -fLO https://raw.githubusercontent.com/bigbob-fun/sailfishos-patch-contact-ringtone/HEAD/patch/patch.json
   curl -fLO https://raw.githubusercontent.com/bigbob-fun/sailfishos-patch-contact-ringtone/HEAD/patch/unified_diff.patch
   ```
3. In Settings → Patchmanager, apply **Ringtone per contact (bigbob.fun)**.
4. Close the People app, and restart the Phone app, which is always loaded. Not during a call, as the normal user (not root):

```
systemctl --user restart voicecall-ui-prestart.service
```

To remove it, unapply the patch in Patchmanager and do step 4 again. All the contacts go back to the usual ringtone.

## Limits

- Tested only on the Jolla Phone (2026), Sailfish OS 5.2.0.22; applies unchanged to 5.2.0.23. The patch declares only these versions as compatible.
- **Not confirmed by a real incoming call yet.** I tested the parts separately: the choice saved from the contact card, the search for the ringtone (contact found, file missing, silent contact, hidden number...), and the chosen file played by the ring event of the phone.
- If a sync deletes and creates a contact again, its ringtone has to be chosen again.
- Before deleting a contact, set its ringtone back to "Usual ringtone": otherwise its numbers may keep the chosen one.
- The added texts are in French when the phone language is French, in English otherwise.

### With the Personal Ringtones app

[Personal Ringtones](https://github.com/CODeRUS/personal-ringtones), by coderus, is a separate application with its own list of numbers, and more features: important contacts that ring even in silent mode, and random ringtones. My phone has it installed, without any setting, and this patch was tested that way. According to its source code, a number set there takes priority over this patch. I have not tested the patch on a phone without it.

## See also

[Topic on the Sailfish OS forum](https://forum.sailfishos.org/t/37939): questions and feedback.

My other patches for the stock apps:

- [Better reminders for the Calendar](https://github.com/bigbob-fun/sailfishos-patch-calendar-reminders): the ringtone screen comes from there.
- [Birthdays: date and age on the home screen](https://github.com/bigbob-fun/sailfishos-patch-calendar-birthday-age)

## Licence

My changes are released under the BSD 3-Clause licence, see [LICENSE](LICENSE). The context lines inside `unified_diff.patch` come from Jolla's files and remain under their original licences (proprietary, © Jolla Ltd. and Open Mobile Platform LLC).

---

*(Written with help from Claude Code; tested and checked by me.)*
