# Getting started

[Back to the overview](../README.md)

## Install

You need a Mac with Apple silicon and macOS 13 or later. Get [YAWF Hub on the Mac App Store](https://apps.apple.com/app/id6782617768). It is free and needs no account.

## Your first file

1. On **Home**, pick an idea such as **Compress**, or open **More tools** to see them all.
2. Choose your file, or drop it into the window.
3. Check the options. Some tools also show a plan to confirm.
4. When the receipt appears, choose **Open**, **Quick Look** or **Show in Finder**.

## If something doesn't work

| What you see | What to try |
| --- | --- |
| Hub asks for a file or folder again | macOS lets Hub use only what you choose. Select it again. |
| The Edge Drop Box doesn't appear | Open **Settings** and check that it is on. Check its screen position and shortcut too. |
| A window or setting looks out of date | Restart Hub, then check the Mac App Store for an update. |
| The same error comes back | Try a sample file with nothing private in it, and note the exact message. |

Still stuck? See the [support page](https://yawf.com/hub/support) or write to [support@yawf.com](mailto:support@yawf.com).

## Check data conversions

Version 3.0 can report success even though part of the data changed. Your original file is not touched, so you can always compare.

- **Long numbers:** formatting JSON can change numbers with 16 or more digits.
- **CSV to JSON:** columns with the same name, extra cells and empty rows can be lost.
- **JSON to CSV:** nested values are not kept.
- **YAML to JSON:** text over several lines and lists of records can be lost.
- **JSON to YAML:** some text can be read as a number or another type by other apps.

Hub 3.0 can also refuse a ZIP archive that it made itself when the contents compress very well. You can open it in Finder instead.
