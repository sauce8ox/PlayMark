# PlayMark / 牌面 — Sports scores, fixtures & match alerts

Football and basketball schedules, match alerts and a small live-score window for Windows.

[Download for Windows](DOWNLOAD.md) · [Release notes](RELEASE_NOTES.md) · [简体中文](README.zh-CN.md)

**Windows preview: [Download PlayMark 0.2.0](https://github.com/sauce8ox/PlayMark/releases/tag/v0.2.0).**

Follow your teams, get an alert five minutes before kick-off, and keep a score window on your desktop while you do something else.

## Screenshots

Follow your teams across competitions, or browse one competition at a time. Screenshots show the English interface; match data and availability change over time.

| NBA scores | Follow your teams |
| --- | --- |
| ![NBA scores](follow-en.png) | ![Followed-team fixtures](following-en.png) |

### Live-score window

![PlayMark live-score window](score-window-en.png)

Keep the score, period and match clock visible while you work.

## What you can do

- See upcoming fixtures, results and standings for supported competitions.
- Follow teams to bring their matches into one view.
- Receive pre-match alerts and open followed matches that are already live.
- Keep an always-on-top score window, with controls to switch between matches.
- See basketball periods and overtime, plus football added time, extra time and penalty shootouts when the data source provides them.
- Expand match cards for available player statistics and match details.
- Switch between English and Simplified Chinese. Match dates and kick-off times use your system time zone.

When the match you are watching finishes, the score window moves to the next enabled match. If none remains, it keeps the final score until you return to the full window.

## Free and Pro

The free edition includes NBA, CBA, Premier League, UEFA Champions League and the FIBA Basketball World Cup Asian Qualifiers.

| Feature | Free | Pro |
| --- | --- | --- |
| Schedules, team following and standings | Included for free competitions | Also available for additional supported competitions |
| Pre-match alerts and score window | Included for free competitions | Also available for additional supported competitions |
| Basketball player statistics and football goals | Included where available | Included where available |
| Basketball quarter scores and team comparisons | — | Included where available |
| Football key events, team statistics and formations | — | Included where available |
| Original theme | Included | Included |
| Dark and light themes | — | Included |

Pro is optional and requires activation. Open the top-right menu and choose **Upgrade to Pro** to access activation. Available competitions and match details depend on the underlying data providers.

## Getting started

1. [Download and install PlayMark](DOWNLOAD.md).
2. Open the top-right menu, choose **Settings**, then select **English** under **Language**.
3. Use **Follow** and the **+** button to choose your teams.
4. Browse fixtures under **Matches**, or open **Standings** for league tables and supported brackets.
5. When an alert appears, use its switches to choose which matches appear in the score window. The clock icon opens the match list again.

Closing the main window hides PlayMark to the Windows system tray. Double-click the tray icon to restore it, or choose **Quit** from its menu to exit.

## Requirements and live data

- 64-bit Windows 10 version 2004 or later, or Windows 11.
- Microsoft .NET Framework 4.8 and Microsoft Edge WebView2 Runtime. The installer checks these requirements; installing a missing runtime needs internet access.
- Internet access for current schedules, scores, account services and update checks.

PlayMark shows scores and match data; it does not stream match video. Watched scores refresh approximately once per minute, with longer retry intervals after network failures. The displayed match clock is a data-provider snapshot, not a second-by-second timer.

PlayMark must remain running for match alerts. Alert delivery and data freshness depend on network access and provider availability. Restart PlayMark after changing your system time zone.

## Feedback

Use this repository's **Issues** tab and choose **Bug report** or **Feature request**. Include the PlayMark version, Windows version, interface language, and the steps needed to reproduce the problem. For match-data issues, include the competition, teams, match date and your time zone.

Remove email addresses and other personal information from screenshots. Never post passwords or activation codes.

## About this repository

This repository provides product information, downloads and issue tracking. The PlayMark application source code is not published here.

PlayMark is an independent application and is not affiliated with the leagues, teams or data providers shown in the app. Third-party components retain their respective licenses; attribution is included with the installer.






