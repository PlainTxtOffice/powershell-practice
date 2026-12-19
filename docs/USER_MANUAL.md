---
last_updated: 2026-12-18
version: 7.1.0
product_versions:
  ios: "1.5.0"
  android: "1.5.0"
generated_from: "dev-docs/specs/USER_MANUAL_SPEC.instructions.md"
---

# User Manual

## Overview

PowerShellPractice is an app for learning common PowerShell commands
(cmdlets) and testing yourself on them. It is for people who are new to
PowerShell or want to refresh their memory of everyday cmdlets, their aliases,
and their syntax.

Study 38 cmdlets in seven categories, mark them as learned, and test yourself
with quizzes. Try examples in the emulator or create a sandbox project to
practice working with files on a virtual Windows computer.

| Item | Details |
| --- | --- |
| Platform | Android, on phones and tablets; iOS, on iPhone and iPad |
| Interface | Four tabs with touch controls for **Home**, **Practice**, **Emulator**, and **Docs** |

<!-- Verified from: platform/ios/powershell-practice.xcodeproj/project.pbxproj [MARKETING_VERSION, TARGETED_DEVICE_FAMILY, INFOPLIST_KEY_CFBundleDisplayName] -->
<!-- Verified from: platform/ios/powershell-practice/ContentView.swift [ContentView, AppTab] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/powershellpractice/feature/root/RootTab.kt [RootTab] -->
<!-- Verified from: platform/ios/powershell-practice/Models/CommandLibrary.swift [CommandLibrary.all] -->
<!-- Verified from: platform/ios/powershell-practice/Models/CommandsProcessesThroughNetworking.swift [CommandLibrary.processesThroughNetworking] -->
<!-- Verified from: platform/ios/powershell-practice/Models/Command.swift [CommandCategory] -->

PowerShellPractice does not run PowerShell commands or connect to a
PowerShell server. It checks your quiz answers on the device.

**Standard** includes the 38 cmdlets, five guides, quizzes, the Windows Terminal
style, and one sandbox project. **Premium** is an optional one-time purchase
through the App Store or Google Play. It adds 35 cmdlets in **Scripting**,
**Remoting & Jobs**, **System Administration**, and **Modules & Data**, plus
five guides. It also unlocks three emulator styles and raises the sandbox
project limit to 30.

To see the price or restore a purchase, tap the gear on **Home** to open
**Settings**, then tap **Unlock Premium**. You can also tap a locked command,
guide, or emulator style. Use **Restore Purchases** with the store account you
used to buy Premium. After purchase, Settings shows **Premium: Unlocked**.

<!-- Verified from: platform/ios/powershell-practice/Views/SettingsView.swift [SettingsView, YourNameView] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/powershellpractice/feature/settings/SettingsScreen.kt [SettingsScreen] -->

On Android, a purchase that Google Play has not finished, such as one paid for
later in cash, shows **Your purchase is waiting for payment or approval** and
leaves Premium locked until Google Play confirms it. If Google Play refunds
the purchase, Premium locks again the next time the app checks. The app checks
that each purchase carries Google Play's signature for this app; if it does
not, the screen says **Your purchase could not be verified. Tap Restore
Purchases to try again.** and Premium stays locked.

<!-- Verified from: platform/ios/powershell-practice/Models/AdvancedLibrary.swift [CommandLibrary.advanced] -->
<!-- Verified from: platform/ios/powershell-practice/Models/AdvancedAdministrationAndData.swift [CommandLibrary.administrationAndData] -->
<!-- Verified from: platform/ios/powershell-practice/Models/AdvancedGuideLibrary.swift [GuideLibrary.advanced] -->
<!-- Verified from: platform/ios/powershell-practice/Premium/Premium.swift [Premium] -->
<!-- Verified from: platform/ios/powershell-practice/Sandbox/SandboxLibrary.swift [standardProjectLimit, projectLimit] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/powershellpractice/domain/AdvancedLibrary.kt [advancedCommands, advancedGuideList] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/powershellpractice/domain/Premium.kt [PremiumProduct, Entitlement, PurchaseOutcome] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/powershellpractice/domain/PurchaseSignature.kt [PurchaseSignature] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/powershellpractice/data/PremiumAccess.kt [PremiumAccess] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/powershellpractice/feature/premium/PremiumScreen.kt [PremiumScreen, PurchaseCard] -->
<!-- Verified from: platform/android/app/src/main/res/values/strings.xml [premium_unlock_for, premium_restore, premium_pending, docs_unlock_premium, docs_premium_unlocked] -->

<!-- Verified from: dev-docs/website/privacy_page.md [What the app keeps on your device] -->

## Installation and Setup

### Check the System Requirements

| Requirement | Details |
| --- | --- |
| Device | Android phone or tablet, or iPhone or iPad |
| Operating system | Android 8.0 or later, or iOS 26.5 or later |
| Account or sign-in | None required |
| Internet connection | Not required to learn or practice |

<!-- Verified from: platform/android/app/build.gradle.kts [minSdk = 26] -->
<!-- Verified from: platform/ios/powershell-practice.xcodeproj/project.pbxproj [IPHONEOS_DEPLOYMENT_TARGET, TARGETED_DEVICE_FAMILY] -->
<!-- Verified from: dev-docs/website/privacy_page.md [TLDR;, Internet] -->

### Install on Android

Install PowerShellPractice from
[Google Play](https://play.google.com/store/apps/details?id=com.plaintxtoffice.powershellpractice).
It needs no account.

<!-- Verified from: platform/android/app/build.gradle.kts [applicationId] -->

### Install on iOS

Install PowerShellPractice on your iPhone or iPad from the
[App Store](https://apps.apple.com/app/id6837567736). It needs no account.

<!-- Verified from: platform/ios/powershell-practice.xcodeproj/project.pbxproj [PRODUCT_BUNDLE_IDENTIFIER, MARKETING_VERSION] -->

### Set Up the App

No setup is needed. The command library is included with the app, and your
progress starts empty the first time you open it.

<!-- Verified from: dev-docs/website/privacy_page.md [Commands you type, What the app keeps on your device] -->
<!-- Verified from: platform/ios/powershell-practice/Models/CommandProgress.swift [CommandProgress] -->

## Starting the Program

### Open PowerShellPractice

1. Tap **PowerShellPractice** on your Home Screen, in the App Library on
   iPhone and iPad, or in the app list on Android.
1. The app opens on **Home**. The gear opens **Settings**. Use the cards to
   start practicing, open the emulator, browse Docs, or check your progress.

<!-- Verified from: platform/ios/powershell-practice.xcodeproj/project.pbxproj [INFOPLIST_KEY_CFBundleDisplayName] -->
<!-- Verified from: platform/ios/powershell-practice/ContentView.swift [ContentView selection] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/powershellpractice/feature/root/RootTab.kt [RootTab.Start] -->

If the app cannot open your saved progress, it shows **Your data couldn't be
opened** instead. See [Troubleshooting](#troubleshooting).

<!-- Verified from: platform/ios/powershell-practice/StorageRecovery.swift [StorageRecoveryGate] -->

### Close PowerShellPractice

The app has no quit command. Leave it the way you leave any other app, such as
by returning to the Home Screen. Learned commands and quiz answers are saved
as you go.

<!-- Verified from: platform/ios/powershell-practice/Views/CommandDetailView.swift [learnedButton] -->
<!-- Verified from: platform/ios/powershell-practice/Views/QuizView.swift [submit] -->

## Getting Around

The app has four tabs in a tab bar. On Android, the tab bar floats at the
bottom of the screen, and windows at least 600 dp wide show the tabs along the
side instead.

Each tab keeps the screens you open in it, such as a cmdlet page or a guide,
while you use another tab, and the tab bar stays visible on those screens.
Quizzes open full screen, without the tab bar. On Android,
tapping the tab you are on returns it to its first screen.

| Tab | What you find there |
| --- | --- |
| **Home** | The Settings gear, cards for the other tabs, **Progress**, and **Send Feedback** |
| **Practice** | Quiz type, cmdlet selection, question count, and **Start Quiz** |
| **Emulator** | Recorded examples and sandbox projects where you work with virtual files and folders |
| **Docs** | **Commands** for the searchable library and **Guides** for short lessons |

Tap **Progress** on Home to see how many cmdlets you have learned and your quiz
accuracy. See [View Your Progress](#view-your-progress).

<!-- Verified from: platform/ios/powershell-practice/FeatureFlags.swift [PracticeOfferText, FeatureFlags] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/powershellpractice/FeatureFlags.kt [FeatureFlags] -->

<!-- Verified from: platform/ios/powershell-practice/ContentView.swift [ContentView] -->
<!-- Verified from: platform/ios/powershell-practice/Views/HomeView.swift [HomeView, HomeDestination, ProgressCard] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/powershellpractice/feature/home/HomeScreen.kt [ProgressCard] -->
<!-- Verified from: platform/ios/powershell-practice/Views/PracticeView.swift [PracticeView] -->
<!-- Verified from: platform/ios/powershell-practice/Views/EmulatorView.swift [EmulatorView] -->
<!-- Verified from: platform/ios/powershell-practice/Views/DocsView.swift [DocsView, DocsSegment, GuideSections] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/powershellpractice/feature/root/RootScreen.kt [RootLayout, RootTabBar, RootRail, RailMinWidth] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/powershellpractice/Navigation.kt [MainNavigation, tabEntryProvider] -->
<!-- Verified from: platform/ios/powershell-practice/Views/PracticeView.swift [fullScreenCover] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/powershellpractice/feature/home/HomeScreen.kt [HomeScreen] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/powershellpractice/feature/docs/DocsScreen.kt [DocsScreen] -->

The three shortcuts on **Home** open the corresponding tabs.

| Card | Description shown |
| --- | --- |
| **Practice** | Test what you know with quizzes. |
| **Emulator** | Type PowerShell examples and see their simulated output. |
| **Docs** | Look up cmdlets, aliases, and guides. |

<!-- Verified from: platform/ios/powershell-practice/Views/HomeView.swift [HomeDestination.detail] -->
<!-- Verified from: platform/android/app/src/main/res/values/strings.xml [home_practice_description, home_emulator_description, home_docs_description] -->

The library uses these categories:

| Category | What it covers |
| --- | --- |
| Getting Help | Discover commands and read their documentation. |
| File System | Navigate folders and manage files. |
| Pipeline & Objects | Filter, sort, and reshape objects in the pipeline. |
| Processes & Services | Inspect and control running programs and services. |
| Output & Formatting | Control how results are displayed and exported. |
| Variables & Content | Read, write, and store data. |
| Networking | Test connections and talk to web services. |

<!-- Verified from: platform/ios/powershell-practice/Models/Command.swift [CommandCategory.blurb] -->

In **Docs**, tap a cmdlet or a guide to open it. Use the back button at the
top left to return to the list. On Android, the system Back gesture closes the
screen you opened; on the first screen of **Practice**, **Emulator**, or
**Docs**, it returns to **Home**.

<!-- Verified from: platform/ios/powershell-practice/Views/DocsView.swift [navigationDestination] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/powershellpractice/feature/root/RootTab.kt [backTarget, visibleTabs] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/powershellpractice/ui/Components.kt [BackNavRow] -->

### Browse and Search the Cmdlet Library

1. Tap the **Docs** tab. **Commands** is shown first; if **Guides** is
   showing, tap **Commands**.
1. Scroll through the categories, or tap the search field, which shows
   **Cmdlet, alias, or task**.
1. Type part of a cmdlet name, an alias, or words from its description. The
   list shows only matching cmdlets.
1. Tap a cmdlet to open it.

A check mark next to a cmdlet means you marked it as learned. If nothing
matches your search, the app shows a no-results message. To clear the search,
tap **Clear search** (the X) in the field.

Cmdlets in the Advanced pack show a lock until you unlock Premium. Tap a locked
cmdlet to see the price or tap **Restore Purchases** if you already bought it.

<!-- Verified from: platform/ios/powershell-practice/Views/DocsView.swift [CommandSearchField, CommandSections.results(in:), CommandRow] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/powershellpractice/feature/docs/DocsScreen.kt [SearchField, CommandListItem, NoResults, LockIcon] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/powershellpractice/feature/docs/CommandListViewModel.kt [commandSections] -->

### Study a Cmdlet

The detail screen for a cmdlet shows:

- Its category, name, and its **Verb** and **Noun** parts.
- A short summary of what it does.
- **Syntax**, showing its common parameters.
- **Aliases**, when the cmdlet has any.
- **Examples**, each with an explanation and its **Output**: what
  PowerShell prints when you run it, or a note that it prints nothing. The
  output is a recorded sample; the app never runs commands.
- A tip, for some cmdlets.
- **Quiz record: X of Y correct**, after you have answered quiz questions
  about it.

<!-- Verified from: platform/ios/powershell-practice/Views/CommandDetailView.swift [CommandDetailView.body, header, ExampleView, ExampleOutput] -->

### Copy a Command

1. Open a cmdlet's detail screen.
1. Next to the syntax or an example, tap the **Copy** button (two overlapping
   pages).
1. The text is placed on the clipboard so you can paste it into another app.

You can also select text in the syntax and examples. Other apps can read text
you paste into them.

<!-- Verified from: platform/ios/powershell-practice/Views/CommandDetailView.swift [CodeBlock] -->
<!-- Verified from: dev-docs/website/privacy_page.md [Copying commands] -->

### Mark a Cmdlet as Learned

1. Open a cmdlet's detail screen.
1. Tap **Mark as Learned** at the bottom of the screen. The button changes to
   **Learned**.
1. To undo it, tap **Learned** again.

Learned cmdlets show a check mark in the **Commands** list, and the **Not Yet
Learned** quiz selection leaves them out. If the change cannot be saved, the
app shows **Couldn't update progress** and leaves your progress unchanged.

<!-- Verified from: platform/ios/powershell-practice/Views/CommandDetailView.swift [learnedButton] -->
<!-- Verified from: platform/ios/powershell-practice/Views/PracticeView.swift [pool(for:)] -->

### Take a Quiz

1. Tap the **Practice** tab.
1. Under **Quiz Type**, choose a quiz type:
   - **Multiple Choice**: pick the right cmdlet from four choices.
   - **Type the Command**: read the description and type the cmdlet. Aliases
     count as correct answers.
1. Under **Commands**, use **Practice** to choose which cmdlets to include.
1. Next to **Questions**, tap **Fewer questions** (minus) or **More
   questions** (plus) to choose how many questions to ask.
1. Tap **Start Quiz**.

<!-- Verified from: platform/ios/powershell-practice/Views/PracticeView.swift [quizTypeSection, commandsSection, startQuizSection] -->
<!-- Verified from: platform/ios/powershell-practice/Theme.swift [QuestionStepper] -->
<!-- Verified from: platform/ios/powershell-practice/Models/Quiz.swift [QuizMode] -->

| Option | Default | Accepted values |
| --- | --- | --- |
| Quiz Type | **Multiple Choice** | **Multiple Choice** or **Type the Command** |
| Practice | **All Commands** | **All Commands**, **Not Yet Learned**, **Needs Review**, or one category |
| Questions | 10 | 5 to 30, in steps of 5 |

<!-- Verified from: platform/ios/powershell-practice/Views/PracticeView.swift [mode, scope, questionCount, PracticeScope] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/powershellpractice/feature/practice/PracticeViewModel.kt [PracticeUiState, MIN_QUESTIONS, MAX_QUESTIONS, QUESTION_STEP] -->

Each question in a quiz is about a different cmdlet. If your selection has
fewer cmdlets than the number of questions, the quiz asks one question per
cmdlet. The **Practice** list shows how many cmdlets each choice contains; on
Android, only the first three choices show a count. **Needs Review** holds the
cmdlets you have missed at least once and answer correctly less than 70% of
the time. **Start Quiz** is unavailable when the selection is empty. For
**Needs Review**, the app explains that commands you miss in quizzes will show
up there.

Standard quizzes draw from seven categories. With Premium, **All Commands**
includes 73 cmdlets, and you can select any of the four additional categories.

<!-- Verified from: platform/ios/powershell-practice/Models/Quiz.swift [QuizBuilder.makeQuestions] -->
<!-- Verified from: platform/ios/powershell-practice/Models/CommandProgress.swift [needsReview] -->
<!-- Verified from: platform/ios/powershell-practice/Views/PracticeView.swift [PracticeScope.menuLabel, startQuizSection footer] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/powershellpractice/feature/practice/PracticeScreen.kt [scopeTitle, ScopePicker] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/powershellpractice/feature/quiz/QuizViewModel.kt [QuizViewModel] -->

These choices apply only to the quiz you start. The app does not keep them
after it closes.

<!-- Verified from: platform/ios/powershell-practice/Views/PracticeView.swift [@State mode, scope, questionCount] -->

### Answer Quiz Questions

The quiz opens full screen and shows the question number, such as
**1 of 10**, and a progress bar.

<!-- Verified from: platform/ios/powershell-practice/Views/QuizView.swift [toolbar, questionView] -->

In a **Multiple Choice** quiz, each question is one of two kinds:

- **Command** shows a cmdlet's description.
- **Alias** asks **Which cmdlet does the alias ... run?** For this kind, only
  the full cmdlet name is correct.

Tap one of the four choices. The correct choice is marked with a check mark,
and a wrong choice you picked is marked with an X.

<!-- Verified from: platform/ios/powershell-practice/Models/Quiz.swift [QuizQuestion.prompt, isCorrect, makeChoices] -->
<!-- Verified from: platform/ios/powershell-practice/Views/QuizView.swift [questionKind, choices] -->

In a **Type the Command** quiz:

1. Read the description.
1. Type the cmdlet name after **PS>** in the **Verb-Noun** field.
1. Tap **Check**, or tap the **Done** key on the keyboard.

Typed answers ignore capitalization and leading or trailing spaces. The full
cmdlet name or any of its aliases is accepted.

<!-- Verified from: platform/ios/powershell-practice/Views/QuizView.swift [typedInput, submitTyped] -->
<!-- Verified from: platform/ios/powershell-practice/Models/Command.swift [Command.matches] -->

After you answer, the app shows **Correct!** or **Not quite. The answer is
...**, followed by an example of the cmdlet. For an alias question it also
shows the cmdlet's summary. Tap **Next Question** to continue, or **See
Results** after the last question.

<!-- Verified from: platform/ios/powershell-practice/Views/QuizView.swift [feedback, safeAreaInset] -->

Each answer is saved as soon as you give it. If it cannot be saved, the app
shows **Couldn't save your answer**. To leave a quiz early, tap **Close** (the
X) at the top left; answers you already gave stay saved.

<!-- Verified from: platform/ios/powershell-practice/Views/QuizView.swift [submit, toolbar, alert] -->

### Review Your Quiz Results

At the end of a quiz, the **Results** screen shows your score, such as **8 /
10**, with a short message. **Review These** lists each cmdlet you missed with
its summary. Tap **Done** to return to the **Practice** tab.

<!-- Verified from: platform/ios/powershell-practice/Views/QuizView.swift [QuizResultsView] -->

### Use the Emulator

In **Examples**, type an example from a cmdlet page or guide to see its recorded
output. For file operations that change a virtual computer, use
[sandbox projects](#use-sandbox-projects).

1. Tap the **Emulator** tab.
1. With **Examples** selected, type `Get-Location` in the command field and tap
   **Run** or use the keyboard submit key.
1. Read the output under your command. Like PowerShell, the emulator ignores
   capitalization and extra spaces.

If the emulator recognizes a cmdlet or alias but has no recorded output for
what you typed, it lists examples. Tap one to put it in the command field.

Tap **Clear Screen** (the eraser) to clear the commands and output. You can
also type `cls`, `clear`, or `Clear-Host`.

You can paste a command with its prompt, such as
`PS C:\Users\alex> Get-Location`. The emulator keeps what you typed while you
use other tabs, until the app closes.

If an example requires the Advanced pack, open **Settings** from **Home** and
tap **Unlock Premium** to see purchase options.

<!-- Verified from: platform/ios/powershell-practice/Views/EmulatorView.swift [EmulatorView, EntryView] -->
<!-- Verified from: platform/ios/powershell-practice/Models/PracticeTerminal.swift [PracticeTerminal.reply] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/powershellpractice/feature/terminal/EmulatorScreen.kt [EmulatorScreen, InputArea] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/powershellpractice/feature/terminal/EmulatorToolbar.kt [EmulatorToolbar] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/powershellpractice/domain/PracticeTerminal.kt [PracticeTerminal.reply, TerminalReply.Locked] -->

### Use Sandbox Projects

A sandbox project is a virtual Windows computer. Commands change only the files
and folders in that project. The app saves your work on your device.

Standard keeps one project, and Premium keeps up to 30. When you reach the
limit, you can keep working with existing projects or delete a project to make
room for another.

1. Tap **Emulator**, then tap **Projects** (the drive icon beside the eraser).
1. Tap **New Project**.
1. Type a name, or leave the suggested one.
1. Choose **Standard Windows** for a `C:` drive laid out like Windows, where you
   are the user `Student` and start in `C:\Users\Student`. Choose **Custom** to
   pick the user name, computer name, drives, home folder, starting folder,
   extra folders, and starter files. The user name starts with the name you
   chose in **Settings**.
1. Tap **Create**. The emulator switches to the new project.

In a project, the prompt shows the current folder, such as
`PS C:\Users\Student>`, and the project's name appears under **Emulator**.
These cmdlets and their aliases work: `Get-Location`, `Set-Location`,
`Get-ChildItem`, `New-Item`, `mkdir`, `Remove-Item`, `Copy-Item`, `Move-Item`,
`Rename-Item`, `Test-Path`, `Get-Content`, `Set-Content`, `Add-Content`, and
`Clear-Host`. For example:

```powershell
New-Item -Path C:\Projects -ItemType Directory
Set-Location C:\Projects
Set-Content -Path test.txt -Value "Hello World"
Get-Content test.txt
```

The last command prints `Hello World`, read from the file the project now
holds. You can also use wildcards such as `*.txt`, `-WhatIf`, several commands
on one line separated by `;`, and environment variables: `$env:USERNAME`
reads one, `$env:NAME = "value"` sets one, and `Get-ChildItem Env:` lists
them. When `Remove-Item` would remove a folder that still has items, it asks
first; type `Y` or `N` and tap **Run**. Pipelines, redirection, variables
other than `$env:`, and other cmdlets are not simulated in projects; the
emulator says so instead of making up output.

On iOS, tap **Hide Keyboard** above the keyboard to put it away, or drag the
output down.

To switch, open the project menu and choose a project or **Examples**. To
rename, reset, or delete a project, open the menu, tap **Manage Projects**, then
tap **…** beside the project. **Reset** puts the project back the way it was
when you created it. Each project is separate: nothing you do in one changes
another. A project keeps its files, folders, current folder, and environment
variables; what is on the screen is cleared when the app closes.

<!-- Verified from: platform/ios/powershell-practice/Views/EmulatorView.swift [projectMenu, inputRow, SandboxEntryView] -->
<!-- Verified from: platform/ios/powershell-practice/Views/NewSandboxProjectView.swift [NewSandboxProjectView] -->
<!-- Verified from: platform/ios/powershell-practice/Views/SandboxProjectsView.swift [SandboxProjectsView] -->
<!-- Verified from: platform/ios/powershell-practice/Sandbox/PowerShell/PowerShellFileCmdlets.swift [PowerShellSandbox.cmdlets] -->
<!-- Verified from: platform/ios/powershell-practice/Sandbox/SandboxLibrary.swift [SandboxLibrary] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/powershellpractice/feature/terminal/EmulatorToolbar.kt [EmulatorToolbar, EmulatorTitle, ProjectMenu] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/powershellpractice/feature/terminal/EmulatorScreen.kt [SandboxEntry, InputArea] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/powershellpractice/feature/terminal/NewSandboxProjectScreen.kt [NewSandboxProjectScreen, NewProjectForm] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/powershellpractice/feature/terminal/SandboxProjectsScreen.kt [SandboxProjectsScreen] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/powershellpractice/domain/sandbox/powershell/PowerShellFileCmdlets.kt [fileCmdlets] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/powershellpractice/data/SandboxLibrary.kt [SandboxLibrary, STANDARD_PROJECT_LIMIT, PROJECT_LIMIT, needsPremiumToCreate] -->

### Read the Guides

1. Tap the **Docs** tab, then **Guides**.
1. Tap a guide to open it.

There are five short guides: **Naming Rules**, **Command Conventions**,
**Piping Techniques**, **Variables and Quoting**, and **Comparison
Operators**. **Naming Rules** covers the Verb-Noun pattern, approved verbs,
singular nouns, capitalization, parameter names and aliases, and how to name
your own functions. Each guide has worked examples with their output. Tap
**Copy** beside a command to paste it into the emulator.

With Premium, the **Advanced** group offers five more guides:
**Handling Errors**, **Functions and Parameters**, **Loops and Conditions**,
**Splatting and Custom Objects**, and **PowerShell Profiles**. They show a lock
until Premium is unlocked.

<!-- Verified from: platform/ios/powershell-practice/Models/GuideLibrary.swift [GuideLibrary.all] -->
<!-- Verified from: platform/ios/powershell-practice/Views/DocsView.swift [DocsSegment, GuideSections, GuideView] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/powershellpractice/feature/docs/DocsScreen.kt [DocsScreen, DocsSegment, GuideListItem] -->

### Read the Privacy Information

1. Tap the gear on **Home** to open **Settings**.
1. Tap **About**, then **Privacy Policy** to open the
   [privacy policy](https://plaintxtoffice.com/apps/powershell-practice/privacy/)
   in your browser.

**About** also links to the app website, Terms of Service, and user manual.

<!-- Verified from: platform/ios/powershell-practice/Views/AboutView.swift [AboutLink] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/powershellpractice/feature/settings/AboutScreen.kt [AboutScreen] -->

### View Your Progress

The **Progress** card on **Home** has a bar and two lines, such as **12 of 38
cmdlets learned** and **Quiz accuracy: 82%**. Before your first quiz answer,
the second line says **No quiz answers yet**.

1. Tap the **Home** tab.
1. Tap the **Progress** card. The **Progress** screen opens.
1. To return, tap the back button at the top left.

The **Progress** screen has these parts:

| Part | What it shows |
| --- | --- |
| **Overview** | The same bar, learned total, and quiz accuracy as the card, and **Quiz answers**, the number of quiz questions you have answered |
| **By Category** | A bar and a total, such as **3 of 9**, for each category |
| **Needs Review** | Each cmdlet you have missed at least once and answered correctly less than 70% of the time, with a score such as **1 of 4 correct**, lowest accuracy first. Tap a cmdlet to open its page. With none, it says **Commands you miss in quizzes will appear here.** |
| **Reset All Progress** | Clears your progress; see [Reset All Progress](#reset-all-progress) |

The card and the screen count the cmdlets you can open. With Standard, that is
the 38 cmdlets of the built-in library; with Premium, the Advanced pack's
cmdlets and categories are counted too. They change as soon as you mark a
cmdlet as learned, answer a quiz question, or reset your progress.

<!-- Verified from: platform/ios/powershell-practice/Views/HomeView.swift [ProgressCard] -->
<!-- Verified from: platform/ios/powershell-practice/Views/ProgressScreen.swift [ProgressScreen] -->
<!-- Verified from: platform/ios/powershell-practice/Models/ProgressSummary.swift [ProgressSummary] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/powershellpractice/feature/home/HomeScreen.kt [ProgressCard] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/powershellpractice/feature/progress/ProgressScreen.kt [ProgressScreen] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/powershellpractice/data/ProgressSummary.kt [progressSummary] -->

### Reset All Progress

**Reset All Progress** clears every learned mark and every cmdlet's quiz
record, so you can start over.

1. On **Home**, tap the gear to open **Settings**, or tap the **Progress** card.
1. Tap **Reset All Progress**.
1. When the app asks **Reset all progress?**, tap **Reset**. To keep your
   progress, tap **Cancel** instead.

This cannot be undone. **Reset All Progress** is unavailable until you have
marked a cmdlet as learned or answered a quiz question. If the reset fails,
the app shows **Couldn't reset progress** and leaves your progress unchanged.
Your app settings and sandbox projects stay intact.

<!-- Verified from: platform/ios/powershell-practice/Views/ResetProgressButton.swift [ResetProgressButton] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/powershellpractice/ui/ResetProgress.kt [ResetRow, ResetDialog] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/powershellpractice/feature/progress/ProgressViewModel.kt [resetProgress, canReset] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/powershellpractice/feature/settings/SettingsViewModel.kt [reset, canReset] -->
<!-- Verified from: platform/android/app/src/main/res/values/strings.xml [reset_all_progress, reset_title, reset_text, reset_confirm, reset_failed_title, cancel] -->

## Settings and Preferences

Tap the gear on **Home** to open **Settings**. The app remembers your choices
when you close it.

| Setting | Default | How to change it |
| --- | --- | --- |
| **Appearance** | **System** | **System** follows your device. Tap **Light** or **Dark** to keep the app in that mode. The change takes effect immediately. |
| **Your Name** | `alex` | Enter 1 to 20 letters A–Z or a–z, digits, hyphens, underscores, or periods. A period cannot come first or last. Clear the field to restore the default. |
| **Emulator Style** | **Windows Terminal** | Tap a style to select it. **Classic Blue**, **Terminal Light**, and **Full Screen** require Premium. |

**Your Name** changes the prompt and sample output in **Examples** and fills in
the user name for new **Custom** projects. The examples in **Docs** keep their
original text.

**Windows Terminal** follows the app’s appearance. In light mode, commands
appear in blue on white. In dark mode, they appear in yellow on black.
**Classic Blue**, **Terminal Light**, and **Full Screen** keep their own
colors in both modes. Every style supports the same commands.

<!-- Verified from: platform/ios/powershell-practice/Views/SettingsView.swift [SettingsView, YourNameView] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/powershellpractice/feature/settings/SettingsScreen.kt [SettingsScreen] -->
<!-- Verified from: platform/ios/powershell-practice/AppAppearance.swift [AppAppearance.colorScheme] -->
<!-- Verified from: platform/ios/powershell-practice/PowerShellPracticeApp.swift [preferredColorScheme] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/powershellpractice/domain/Appearance.kt [Appearance.isDark] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/powershellpractice/MainActivity.kt [PowerShellPracticeTheme] -->
<!-- Verified from: platform/ios/powershell-practice/Emulator/UserName.swift [UserName] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/powershellpractice/domain/UserName.kt [UserName] -->
<!-- Verified from: platform/ios/powershell-practice/Premium/EmulatorStyle.swift [EmulatorStyle] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/powershellpractice/domain/EmulatorStyle.kt [EmulatorStyle] -->
<!-- Verified from: platform/ios/powershell-practice/Emulator/EmulatorPalette.swift [EmulatorPalette] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/powershellpractice/domain/EmulatorPalette.kt [EmulatorPalette] -->

## Importing and Exporting

Not Applicable.
<!-- Verified from: platform/ios/powershell-practice/Views/CommandDetailView.swift, platform/ios/powershell-practice/Views/DocsView.swift, dev-docs/website/privacy_page.md [Commands you type] -->

## Commands and Shortcuts

The app has no keyboard shortcuts. These on-screen controls perform its main
actions.

| Control | Where | What it does |
| --- | --- | --- |
| **Home**, **Practice**, **Emulator**, and **Docs** | Tab bar | Switch between the main screens |
| **Practice**, **Emulator**, and **Docs** cards | **Home** | Switch to that tab |
| **Settings** | Gear on **Home** | Change the app’s appearance, set the emulator name and style, or open Premium |
| **Send Feedback** | **Home** or **Settings** | Opens the feedback screen |
| **Commands** / **Guides** | **Docs**, top of the screen | Switches between the cmdlet library and the guides |
| Search field | **Docs**, **Commands** | Filters cmdlets by name, alias, or description |
| **Privacy Policy** | **Settings**, **About** | Opens the app's privacy policy in your browser |
| **Reset All Progress** | **Settings** or **Progress** | Clears learned marks and quiz records after confirmation |
| **Copy** | Cmdlet detail or a guide | Copies the syntax or an example to the clipboard |
| **Mark as Learned** / **Learned** | Cmdlet detail | Marks or unmarks the cmdlet as learned |
| **Start Quiz** | **Practice** | Starts a quiz with the chosen options |
| **Check** | Quiz, **Type the Command** | Checks your typed answer |
| **Next Question** / **See Results** | Quiz | Moves to the next question or the results |
| **Close** | Quiz, top left | Leaves the quiz |
| **Run** | **Emulator** | Shows recorded output in Examples or applies a simulated command to the active project |
| **Projects** | **Emulator**, drive icon beside the eraser | Switches between Examples and saved projects or lets you create and manage projects |
| **Clear Screen** | **Emulator**, top of the screen | Clears the commands and output shown |

<!-- Verified from: platform/ios/powershell-practice/ContentView.swift [ContentView] -->
<!-- Verified from: platform/ios/powershell-practice/Views/HomeView.swift [HomeView] -->
<!-- Verified from: platform/ios/powershell-practice/Views/DocsView.swift [DocsView, CommandSearchField, GuideSections] -->
<!-- Verified from: platform/ios/powershell-practice/Views/CommandDetailView.swift [CodeBlock, learnedButton] -->
<!-- Verified from: platform/ios/powershell-practice/Views/PracticeView.swift [Start Quiz] -->
<!-- Verified from: platform/ios/powershell-practice/Views/QuizView.swift [typedInput, toolbar, safeAreaInset] -->
<!-- Verified from: platform/ios/powershell-practice/Views/EmulatorView.swift [toolbar, inputRow] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/powershellpractice/feature/terminal/EmulatorToolbar.kt [EmulatorToolbar, ProjectMenu] -->
<!-- Verified from: platform/android/app/src/main/res/values/strings.xml [tab_home, tab_practice, tab_emulator, tab_docs, feedback, docs_commands, docs_guides, terminal_run, sandbox_projects, terminal_clear] -->

## Your Data Files

The app keeps its records inside its own storage on your device. You do not
open or edit these records by hand, and the app does not show their location.

| Data | Where it is stored | Can you edit it? |
| --- | --- | --- |
| Cmdlet library | Included with the app | No |
| Learned cmdlets and quiz answers for each cmdlet | The app's private storage on your device: an on-device library on iPhone and iPad, and the `progress.db` database on Android | No; change it through the app |
| App appearance, emulator name, and emulator style | The app's private settings on the device | Yes, in **Settings** |
| Sandbox projects | The app's private storage on the device, one file per project | Yes, in **Emulator** |

<!-- Verified from: platform/ios/powershell-practice/PowerShellPracticeApp.swift [StorageRecovery schema, AppStorage] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/powershellpractice/di/AppModule.kt [appearanceSetting, emulatorStyleSetting, userNameSetting] -->
<!-- Verified from: platform/ios/powershell-practice/StorageRecovery.swift [ModelContainer, isStoredInMemoryOnly: false] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/powershellpractice/di/AppModule.kt [Room.databaseBuilder "progress.db"] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/powershellpractice/data/SandboxProjectStore.kt [SandboxFileStore] -->
<!-- Verified from: platform/ios/powershell-practice/Models/CommandProgress.swift [CommandProgress] -->
<!-- Verified from: dev-docs/website/privacy_page.md [What the app keeps on your device, Backup] -->

To remove your learned marks and quiz records, use
[Reset All Progress](#reset-all-progress). To remove everything the app
stores, delete the app; on Android, you can instead clear the app's storage in
the device settings. Device backups may keep earlier copies.
On iPhone and iPad, iCloud Backup and computer backups can include the app's
data; on Android, Android backup and device transfer can include it. The app
has no user-visible log files.

<!-- Verified from: platform/ios/powershell-practice/Views/DocsView.swift [ResetProgressButton] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/powershellpractice/feature/docs/DocsScreen.kt [ResetRow] -->
<!-- Verified from: platform/android/app/src/main/AndroidManifest.xml [android:allowBackup] -->
<!-- Verified from: platform/ios/powershell-practice/AppDiagnostic.swift [AppDiagnostic] -->

## Troubleshooting

| Symptom | Likely Cause | Resolution |
| --- | --- | --- |
| **Your data couldn't be opened** appears when the app starts. | The app could not open its saved progress. Your saved data stays on the device unchanged. | Tap **Retry**. If it still fails, tap **Continue Without Saving** to use the app, but anything you add or change in that session is not saved. |
| A banner says **Your data couldn't be opened. Changes won't be saved.** | You chose **Continue Without Saving**. | Fully close the app and open it again to retry opening your saved progress. |
| **Start Quiz** is unavailable. | The chosen **Practice** selection has no cmdlets, such as **Needs Review** before you have missed any questions. | Choose **All Commands**, **Not Yet Learned**, or a category. |
| A quiz has fewer questions than you chose. | The selection has fewer cmdlets than the **Questions** value. | Choose a larger selection to get more questions. |
| **Couldn't update progress** appears. | The learned status could not be saved. | Tap **OK** and try again. Your progress was not changed. |
| **Couldn't save your answer** appears during a quiz. | The answer could not be recorded. | Tap **OK** and continue. That question's result was not recorded. |
| The emulator does not recognize a command. | Examples mode uses the built-in examples. | Check the spelling or copy an example from **Docs**. |
| There is no **Progress** tab. | Progress opens from Home. | Tap **Home**, then **Progress** to see your quiz accuracy and cmdlets that need review. |
| The **Premium** screen says **Google Play is not available right now.** (Android) | The app could not get the price from Google Play. The device may be offline, have no Google Play Store, or have no Google account signed in. | Check the connection and the Play Store, then tap **Try Again**. The rest of the app works as before. |
| **Reset All Progress** is unavailable. | There are no learned marks or quiz records to clear. | Nothing needs resetting. |
| **Couldn't reset progress** appears. | The records could not be cleared. | Tap **OK** and try again. Your progress was not changed. |

<!-- Verified from: platform/ios/powershell-practice/StorageRecovery.swift [StorageRecoveryGate] -->
<!-- Verified from: platform/ios/powershell-practice/Views/PracticeView.swift [Start Quiz, footer] -->
<!-- Verified from: platform/ios/powershell-practice/Models/Quiz.swift [QuizBuilder.makeQuestions, isCorrect] -->
<!-- Verified from: platform/ios/powershell-practice/Views/CommandDetailView.swift [alert, Quiz record] -->
<!-- Verified from: platform/ios/powershell-practice/Views/QuizView.swift [alert] -->
<!-- Verified from: platform/ios/powershell-practice/Views/EmulatorView.swift [EntryView unknown] -->
<!-- Verified from: platform/android/app/src/main/res/values/strings.xml [terminal_unknown] -->

## FAQ

### Does the app run PowerShell commands?

No. In **Examples**, the emulator displays recorded output. In a sandbox
project, it simulates file commands on a virtual computer. It never runs
PowerShell on your device or connects to a PowerShell server.

<!-- Verified from: dev-docs/website/privacy_page.md [Commands you type] -->
<!-- Verified from: platform/ios/powershell-practice/Views/EmulatorView.swift [transcript] -->

### Do I need an internet connection?

You can study, take quizzes, and practice offline. Buying or restoring Premium
needs a connection to the App Store or Google Play. Opening website links, using
the feedback form, and sending email also require a connection.

<!-- Verified from: dev-docs/website/privacy_page.md [Internet, Premium] -->
<!-- Verified from: platform/ios/powershell-practice/Views/AboutView.swift [AboutLink] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/powershellpractice/feature/settings/AboutScreen.kt [AboutScreen] -->
<!-- Verified from: platform/ios/powershell-practice/Feedback.swift [FeedbackView] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/powershellpractice/data/PlayBillingStore.kt [PlayBillingStore] -->
<!-- Verified from: platform/android/app/src/main/res/values/strings.xml [premium_store_unavailable, premium_try_again] -->

### Do aliases count as answers?

In a **Type the Command** quiz, yes: the full cmdlet name or any listed alias
is correct. In a **Multiple Choice** alias question, you choose the cmdlet
that the alias runs.

<!-- Verified from: platform/ios/powershell-practice/Models/Quiz.swift [QuizMode.blurb, QuizQuestion.isCorrect] -->

### How does a cmdlet get into the Needs Review selection?

A cmdlet is included after you miss it at least once and your correct
answers for it fall below 70%. It leaves the selection when your accuracy for
it reaches 70% or more.

<!-- Verified from: platform/ios/powershell-practice/Models/CommandProgress.swift [needsReview] -->

### Does the app collect analytics or require an account?

No. The app contains no analytics, advertising, or tracking code and has no
accounts or sign-in.

<!-- Verified from: dev-docs/website/privacy_page.md [TLDR;, Crash reports] -->

## Feedback

Use the [feedback form](https://plaintxtoffice.com/feedback/) or email
[feedback@plaintxtoffice.com](mailto:feedback@plaintxtoffice.com).

<!-- Verified from: platform/ios/powershell-practice/Feedback.swift [Feedback, FeedbackButton, FeedbackView] -->
<!-- Verified from: platform/ios/powershell-practice/Views/HomeView.swift [HomeView] -->
<!-- Verified from: platform/ios/powershell-practice/Views/SettingsView.swift [SettingsView, YourNameView] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/powershellpractice/feature/settings/SettingsScreen.kt [SettingsScreen] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/powershellpractice/feature/home/HomeScreen.kt [FeedbackPill] -->

### Send Feedback from the App

1. Tap **Send Feedback** on **Home** or in **Settings**.
1. Choose a bug report or feature request to prepare an email. On Android, enter
   your details and tap **Send by email**. You can also choose
   **Use the Web Form** to open the feedback form in a browser.
1. Review the email before sending it. It includes the app version, operating
   system version, and device model. The app leaves out your learned cmdlets,
   quiz answers, and projects. You decide whether to send it.

<!-- Verified from: platform/ios/powershell-practice/Feedback.swift [Feedback, FeedbackView] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/powershellpractice/feature/feedback/FeedbackScreen.kt [FeedbackScreen] -->
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/powershellpractice/feature/home/HomeScreen.kt [FeedbackPill] -->

## Glossary

| Term | Meaning |
| --- | --- |
| Alias | A short alternative name for a cmdlet, such as `ls` for `Get-ChildItem`. |
| Cmdlet | A PowerShell command named in Verb-Noun form, such as `Get-Process`. |
| Emulator | The tab where you can try recorded examples and practice file commands in sandbox projects. |
| Learned | A cmdlet you marked with **Mark as Learned**. |
| Needs Review | Cmdlets you missed at least once and answer correctly less than 70% of the time. |
| Pipeline | Cmdlets joined with `\|`, so that each one works on the objects the one before it sends. |
| Quiz record | The count of your correct and total quiz answers for one cmdlet, shown on its detail screen. |
| Syntax | The pattern for running a cmdlet, with its common parameters. |

<!-- Verified from: platform/ios/powershell-practice/Models/Command.swift [Command] -->
<!-- Verified from: platform/ios/powershell-practice/Models/CommandLibrary.swift [Get-ChildItem aliases] -->
<!-- Verified from: platform/ios/powershell-practice/Models/CommandProgress.swift [needsReview] -->
<!-- Verified from: platform/ios/powershell-practice/Views/CommandDetailView.swift [Quiz record] -->
