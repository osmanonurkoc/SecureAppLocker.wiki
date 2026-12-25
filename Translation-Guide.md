# Translation Guide

Thank you for helping translate **SecureAppLocker** into your language! You do not need any programming experience or special software. All you need is **Windows Notepad**, **SecureAppLocker**, and a web browser.

> **Looking to update an existing language?** Check [`Languages/STATUS.md`](https://github.com/osmanonurkoc/SecureAppLocker/blob/main/Languages/STATUS.md) first to see missing keys, updated English text, and removed keys for every language, then jump to [Updating an Existing Translation](#updating-an-existing-translation).

---

## Step 1: Get the Template File

You only need to edit a single text file called `en.template.json`. You can get it in two ways:

- **Option A (If SecureAppLocker is already installed):**
  1. Open **SecureAppLocker Manager**.
  2. Go to the **Language** tab on the left menu.
  3. Click **Open Languages Folder**.
  4. Copy `en.template.json` and paste it onto your Desktop.

- **Option B (Download from GitHub):**
  1. Open [Languages/en.template.json](https://github.com/osmanonurkoc/SecureAppLocker/blob/main/Languages/en.template.json).
  2. Click the **Download raw file** button (downward arrow icon) at the top right of the file view.

---

## Step 2: Rename the File

**Any language is welcome.** Rename your copy of `en.template.json` using your language's 2-letter ISO 639-1 code (or regional code like `pt-br` / `zh-cn`), keeping `.json` at the end.

The table below shows a few common examples only:

| Language | File Name | `code` Value |
| :--- | :--- | :--- |
| German | `de.json` | `de` |
| Spanish | `es.json` | `es` |
| French | `fr.json` | `fr` |
| Italian | `it.json` | `it` |
| Portuguese (Brazil) | `pt-br.json` | `pt-br` |
| Japanese | `ja.json` | `ja` |
| Korean | `ko.json` | `ko` |
| Chinese (Simplified) | `zh-cn.json` | `zh-cn` |

Not listed above? Find your language's 2-letter code in the full list here:
[List of ISO 639 Language Codes (Wikipedia)](https://en.wikipedia.org/wiki/List_of_ISO_639_language_codes)

> **Tip:** If Windows hides `.json` at the end of file names, open File Explorer, click **View > Show > File name extensions** (Windows 11) or check **File name extensions** in the **View** tab (Windows 10) so you do not accidentally name the file `de.json.txt`.

---

## Step 3: Translate the File in Notepad

Right-click your renamed `.json` file and choose **Open with > Notepad** (or any text editor you prefer).

### 1. Fill in the `meta` section at the top

Update the values inside the quotes to match your language and credit information:

```json
  "meta": {
    "code": "de",
    "name": "German",
    "nativeName": "Deutsch",
    "author": "Your Name or @username",
    "version": "1.2.2"
  },
```

- `code`: The same short code used in the file name (e.g., `de`).
- `name`: The English name of your language (e.g., `German`).
- `nativeName`: The name of your language in that language (e.g., `Deutsch`). This is what users see in the dropdown menu.
- `author`: Your name or GitHub handle for credit in the app.
  - **Updating or taking over an existing translation?** Never remove the original translator's name. Append yours after a comma (e.g., `"@originalAuthor, @yourUsername"`).
- `version`: Set this to the version shown in `en.template.json` (e.g., `1.2.2`). When updating an older translation, update `version` once you have reviewed all missing and changed strings so [`Languages/STATUS.md`](https://github.com/osmanonurkoc/SecureAppLocker/blob/main/Languages/STATUS.md) marks your language as up to date.

### 2. Translate the `strings` section

Every line looks like this:

```json
    "Nav.Apps": "Apps",
```

**Only translate the text on the RIGHT side of the colon (`:`).** Never change the key on the left side.

- **Correct:** `"Nav.Apps": "Anwendungen",`
- **Wrong:** `"Nav.Anwendungen": "Anwendungen",`

### Important Rules & Quality Guidelines

1. **Keep all quotation marks (`"`) and commas (`,`) at the end of lines.**
   - Only the very last line inside `"strings"` has no comma at the end.
   - Avoid using double quotes (`"`) inside your translated text. Use single quotes (`'`) instead.
2. **Do not remove or alter placeholders like `{0}`, `{1}`, or `{1:D2}`.**
   The app automatically replaces these with numbers, file names, or times. You can move them to wherever they sound natural in your language:
   - English: `"Apps.AddedMultiple": "{0} applications added. Click 'Save Configuration' to apply.",`
   - German: `"Apps.AddedMultiple": "{0} Anwendungen hinzugefügt. Klicken Sie zum Übernehmen auf 'Konfiguration speichern'.",`
3. **Keep `\n` as it is.**
   `\n` creates a line break inside dialogs. Do not press the Enter key inside a quoted sentence.
4. **Keep UI labels concise (watch for long text):**
   Some languages (such as German, French, Russian, or Greek) naturally produce longer words than English. Keep **navigation tab names** (`Nav.*`), **button labels**, **badges** (`Running`, `Store`), **toggle labels** (`Common.Active`, `Common.Enabled`, `Common.Disabled`), and **dialog buttons** short and punchy so they do not get clipped or overflow buttons. Descriptions and info messages wrap onto multiple lines and have plenty of room.
5. **No raw machine translations:**
   Please do not submit unreviewed output copied directly from Google Translate, DeepL, or AI tools. Automated translations often mangle security terms (such as "Parent Process", "Elevated", "System Hardening", "Background-Safe", or "Trusted Exceptions") and break UI consistency. If you use a tool as a starting draft, review and rewrite every line manually as a native or fluent speaker.
6. **Unsure about a line?**
   Leave it in English or skip it rather than guessing. SecureAppLocker automatically falls back to English for any missing or empty entry, so a clean partial translation is much better than an inaccurate full one.
7. **Save the file:** Press **Ctrl + S** in Notepad. (Windows 10 and 11 Notepad saves as UTF-8 by default, which supports all alphabets and special characters.)

---

## Step 4: Test Your Translation Live (Required)

Before submitting, you **must** test your translation inside SecureAppLocker to confirm the file loads cleanly and all text fits the interface:

1. Open **SecureAppLocker Manager** and go to the **Language** tab.
2. Click **Open Languages Folder**.
3. Copy your `.json` file into that folder. *(Windows may ask for Administrator permission since the folder is inside Program Files; click **Continue**.)*
4. Return to Manager and click **Reload**.
5. Select your language from the dropdown menu.
6. Open every tab in Manager (`Apps`, `Protection`, `USB Keys`, `Password`, `Backup & Logs`, `Audit Logs`, `Language`, `About`), open **Select from Start Menu...**, and trigger at least one password prompt.
7. Check specifically that:
   - No button text, left menu item, badge, or toggle switch label is truncated or overflowing.
   - Dynamic messages (status bars, pause countdowns, lockout warnings, dialogs) display numbers and names properly in place of `{0}` placeholders.

> **Troubleshooting:** If your language does not appear in the dropdown after clicking **Reload**, there is likely a missing comma or quotation mark in the file. Paste the contents of your file into [jsonlint.com](https://jsonlint.com/) to locate the exact line with the syntax error.

---

## Step 5: Submit Your Translation

### Option A: Pull Request (Recommended)

Submitting a Pull Request is the preferred way to contribute. It makes reviewing and merging faster, runs automated validation on GitHub, and lists you in the repository's **Contributors** section.

#### 1. Validate Locally (Recommended)

If you have the repository locally, run the validation script to check JSON syntax, coverage, and placeholder consistency before opening a PR (works on both Windows PowerShell 5.1 and PowerShell 7):

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\Validate-Languages.ps1
```

Make sure your language file reports **no `[ERROR]` lines**. *(If you are editing directly in the browser on GitHub, you can skip this local step—GitHub Actions runs the exact same script automatically on your PR.)*

#### 2. Upload and Open a Pull Request via the GitHub Website (No Git CLI Needed)

1. Sign in to GitHub and open the [SecureAppLocker repository](https://github.com/osmanonurkoc/SecureAppLocker).
2. Click **Fork** in the top-right corner, then click **Create fork**.
3. In your forked repository, click the **`Languages`** folder.
4. Add or update your file:
   - **For a new language:** Click **Add file > Upload files**, drag your tested `<code>.json` file into the upload area, write a short message (e.g., `Add German translation`), and click **Commit changes**.
   - **For updating an existing language:** Either upload your updated file with the exact same name via **Add file > Upload files** to replace it, or open the existing file, click the pencil icon (**Edit this file**), paste your updated text, and click **Commit changes**.
5. Return to the main page of your fork. You will see a banner saying *"This branch is 1 commit ahead..."*. Click **Contribute > Open pull request**.
6. Set a clear title (e.g., `Add German (de) translation` or `Update German (de) translation for v1.2.2`) and click **Create pull request**.

#### 3. Automated Checks & Post-Merge Formatting (GitHub Actions)

> **Automated Check on GitHub:** Once your Pull Request is open, GitHub Actions automatically runs `Validate-Languages.ps1` against your file under the **Validate Language Files** check.
> - Wait for the check to turn **green** on your Pull Request page. *(If this is your first contribution to the repository, the check may wait briefly for a maintainer to approve running it.)*
> - If the check shows a **red X**, click **Details** next to **Validate Language Files** to see the exact JSON syntax, metadata, or placeholder error, then edit your file in your fork to fix it. The check re-runs automatically on every commit.
> - **Automatic key ordering:** You do not need to manually sort new keys to match `en.template.json`. After your PR is merged, GitHub Actions automatically aligns key order (preserving all Unicode/CJK/RTL characters verbatim) and refreshes [`Languages/STATUS.md`](https://github.com/osmanonurkoc/SecureAppLocker/blob/main/Languages/STATUS.md).

#### Prefer Git CLI?

If you already use Git from the command line, fork and clone the repository, place your file in `Languages/<code>.json`, run the validation command above, push to a branch, and open a PR targeting `main`. See [GitHub's guide on creating a pull request from a fork](https://docs.github.com/articles/creating-a-pull-request-from-a-fork) if needed.

---

### Option B: Submit via GitHub Issue (Alternative)

If you run into trouble with Pull Requests, you can still submit your tested translation through an Issue:

1. Go to the [New Issue page](https://github.com/osmanonurkoc/SecureAppLocker/issues/new) (a free GitHub account is required).
2. Set the **Title** to something like: `Translation: German (de)`
3. Confirm in the description that you tested the file live in SecureAppLocker Manager and checked for clipped text.
4. Drag and drop your `.json` file into the description box (rename it to `.txt` if GitHub does not accept `.json`, or paste the full text inside a code block).
5. Click **Create**. I will review and add it to the repository with credit to you.

---

## Updating an Existing Translation

[`Languages/STATUS.md`](https://github.com/osmanonurkoc/SecureAppLocker/blob/main/Languages/STATUS.md) is automatically updated whenever English strings change, so you do not have to manually diff `en.template.json`.

1. Open [`Languages/STATUS.md`](https://github.com/osmanonurkoc/SecureAppLocker/blob/main/Languages/STATUS.md) and expand your language under **Per-Language Changes Needed**.
2. Open your existing `Languages/<code>.json` file (from the [Languages folder](https://github.com/osmanonurkoc/SecureAppLocker/tree/main/Languages) or via **Language > Open Languages Folder**).
3. Apply the three sections shown for your language:
   - **Missing keys:** Copy the ready-to-paste JSON snippet and paste it at the **end** of `"strings"` (remember to add a comma `,` to the previous last line), then translate the values. You do not need to place keys in template order—GitHub Actions sorts them automatically after merge.
   - **Updated English text:** Review the *Previous → Current → Current Translation* table, find each key in your file with `Ctrl+F`, and update your translation if the meaning changed.
   - **Removed keys:** Delete any listed keys that are no longer used.
4. Update `meta.version` to match the current template version in `en.template.json` (only after reviewing all missing and updated entries).
5. Keep the original translator's credit in `meta.author` and append your name or handle after a comma.
6. Test live in Manager (Step 4) and submit via **Option A** (or **Option B**).