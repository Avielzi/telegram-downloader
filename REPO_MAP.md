# מפת הריפו (REPO_MAP)

> קובץ שנוצר אוטומטית. לא עורכים ידנית. מריצים מחדש:
> `python3 .claude/repo-map/repo_map.py`
> הגרסה ל-Claude: [`repo-map.json`](./repo-map.json). הגלובוס האינטראקטיבי: [`repo-map.html`](./repo-map.html) (מורידים ופותחים בדפדפן).

**20 קבצים, 2 קשרים, 0 הפניות שבורות.**

## תרשים

חץ מלא: קישור Markdown. חץ מקווקו: אזכור נתיב בתוך `backticks`. חץ עבה: import בקוד. צבע לפי `status`: ירוק approved, צהוב experimental, כתום draft, אפור deprecated, לבן בלי סטטוס. החצים שיוצאים מ-`INDEX.md` ומ-`README.md` לא מצוירים כי הם מפנים כמעט לכל קובץ. הם מופיעים בטבלאות וב-JSON.

```mermaid
flowchart LR
  n__gitattributes[".gitattributes"]
  n__gitignore[".gitignore"]
  n_CHANGELOG_md["CHANGELOG.md"]
  n_LICENSE["LICENSE"]
  n_QUICKSTART_md["QUICKSTART.md"]
  n_README_md["README.md"]
  n_check_dependencies_bat["check_dependencies.bat"]
  n_download_offline_bat["download_offline.bat"]
  n_i18n_py["i18n.py"]
  n_install_bat["install.bat"]
  n_install_offline_bat["install_offline.bat"]
  n_quick_install_bat["quick_install.bat"]
  n_repair_bat["repair.bat"]
  n_requirements_txt["requirements.txt"]
  n_run_bat["run.bat"]
  n_telegram_downloader_py["telegram_downloader.py"]
  n_uninstall_bat["uninstall.bat"]
  n_uninstall_py["uninstall.py"]
  subgraph n_dir__claude[".claude/"]
    n__claude_settings_json["settings.json"]
  end
  subgraph n_dir_assets["assets/"]
    n_assets_ui_mockup_png["ui_mockup.png"]
  end
  n_telegram_downloader_py ==> n_i18n_py
```

## הקבצים המרכזיים

הקבצים שהכי הרבה קבצים אחרים מפנים אליהם.

| קובץ | נכנסים | יוצאים | סטטוס |
|---|---|---|---|
| [`LICENSE`](./LICENSE) | 1 | 0 | - |
| [`i18n.py`](./i18n.py) | 1 | 0 | - |

## כל הקבצים

| קובץ | סוג | סטטוס | נכנסים | יוצאים | כותרת |
|---|---|---|---|---|---|
| [`.claude/settings.json`](./.claude/settings.json) | config | - | 0 | 0 |  |
| [`.gitattributes`](./.gitattributes) | asset | - | 0 | 0 |  |
| [`.gitignore`](./.gitignore) | asset | - | 0 | 0 |  |
| [`CHANGELOG.md`](./CHANGELOG.md) | doc | - | 0 | 0 | 📝 CHANGELOG - Telegram Downloader |
| [`LICENSE`](./LICENSE) | asset | - | 1 | 0 |  |
| [`QUICKSTART.md`](./QUICKSTART.md) | doc | - | 0 | 0 | ⚡ התחלה מהירה |
| [`README.md`](./README.md) | doc | - | 0 | 1 | 🚀 Telegram Downloader Ultimate Pro |
| [`assets/ui_mockup.png`](./assets/ui_mockup.png) | asset | - | 0 | 0 |  |
| [`check_dependencies.bat`](./check_dependencies.bat) | asset | - | 0 | 0 |  |
| [`download_offline.bat`](./download_offline.bat) | asset | - | 0 | 0 |  |
| [`i18n.py`](./i18n.py) | code | - | 1 | 0 |  |
| [`install.bat`](./install.bat) | asset | - | 0 | 0 |  |
| [`install_offline.bat`](./install_offline.bat) | asset | - | 0 | 0 |  |
| [`quick_install.bat`](./quick_install.bat) | asset | - | 0 | 0 |  |
| [`repair.bat`](./repair.bat) | asset | - | 0 | 0 |  |
| [`requirements.txt`](./requirements.txt) | asset | - | 0 | 0 |  |
| [`run.bat`](./run.bat) | asset | - | 0 | 0 |  |
| [`telegram_downloader.py`](./telegram_downloader.py) | code | - | 0 | 1 |  |
| [`uninstall.bat`](./uninstall.bat) | asset | - | 0 | 0 |  |
| [`uninstall.py`](./uninstall.py) | code | - | 0 | 0 |  |

## בריאות הריפו

### הפניות שבורות

אין.

### קבצים ששום קובץ לא מפנה אליהם

- `CHANGELOG.md`
- `QUICKSTART.md`
- `README.md`
- `telegram_downloader.py`
- `uninstall.py`
