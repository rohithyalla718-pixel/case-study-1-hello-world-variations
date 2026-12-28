<div align="center">

<img src="docs/banner.png" width="100%" alt="Hello World Variations — Case Study 1 banner" />

# Hello World Variations

### Module 1 · Case Study 1 — Mobile Application Development using Android

[![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)](https://kotlinlang.org/)
[![Android Studio](https://img.shields.io/badge/Android%20Studio-3DDC84?style=for-the-badge&logo=androidstudio&logoColor=white)](https://developer.android.com/studio)
[![Material 3](https://img.shields.io/badge/Material%203-6750A4?style=for-the-badge&logo=materialdesign&logoColor=white)](https://m3.material.io/)
[![Android 7.0+](https://img.shields.io/badge/Android-7.0%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://developer.android.com/)

**Three separate Android applications. One greeting, three layout techniques.**

Each app displays **Hello World** with a button that changes the displayed text —
built once with **LinearLayout**, once with **RelativeLayout**, and once with
**ConstraintLayout** — and extended into a small adventure with an enter-name
start page, a tap game, a quiz and swipe cards.

</div>

---

## 🎬 Demo Preview

<div align="center">

<img src="docs/demo.gif" width="300" alt="Animated preview of the Hello World Variations app flow" />

**▶️ [Watch the demo video (MP4)](docs/demo.mp4)**

<sub>Preview generated from the app's UI design. Run any of the three apps in Android Studio to see it live on a device.</sub>

</div>

| Enter Name | Home | Hello World |
| :---: | :---: | :---: |
| <img src="docs/screenshots/01-enter-name.png" width="240" alt="Enter name screen" /> | <img src="docs/screenshots/02-home.png" width="240" alt="Home screen" /> | <img src="docs/screenshots/03-hello-world.png" width="240" alt="Hello World screen" /> |

| Tap Game | Quiz Time | Swipe Cards |
| :---: | :---: | :---: |
| <img src="docs/screenshots/04-tap-game.png" width="240" alt="Tap game screen" /> | <img src="docs/screenshots/05-quiz.png" width="240" alt="Quiz screen" /> | <img src="docs/screenshots/06-swipe-cards.png" width="240" alt="Swipe cards screen" /> |

---

## 📱 The Three Applications

| Icon | App | Layout technique | Theme |
| :---: | --- | --- | :---: |
| <img src="docs/icon-linearlayout.png" width="64" height="64" alt="LinearLayout app icon" /> | [**HelloWorldLinearLayout**](HelloWorldLinearLayout/) | LinearLayout — vertical stacking, `gravity`, `layout_weight` | Indigo → Violet |
| <img src="docs/icon-relativelayout.png" width="64" height="64" alt="RelativeLayout app icon" /> | [**HelloWorldRelativeLayout**](HelloWorldRelativeLayout/) | RelativeLayout — position relative to parent & siblings | Cyan → Blue |
| <img src="docs/icon-constraintlayout.png" width="64" height="64" alt="ConstraintLayout app icon" /> | [**HelloWorldConstraintLayout**](HelloWorldConstraintLayout/) | ConstraintLayout — flat hierarchy, constraints on every side | Orange → Pink |

> The three apps share the same flow and features. What changes is **how every
> screen is arranged** — each app's layouts are written in its own technique,
> so the same UI can be compared across all three approaches.

---

## ✨ App Flow & Features

1. **👋 Enter Name** — the start page asks for your name and remembers it
   (`SharedPreferences`), so the app greets you personally on every visit.
2. **🏠 Home** — “Hello, *your name*!”, with a menu of four activities.
3. **👋 Hello World** — the Case Study core: a `TextView` showing
   **Hello World!** and a **Change Text** button that cycles the greeting
   (including one with your name) and counts your taps.
4. **👆 Tap Game** — how many taps in 10 seconds? The status text changes as
   your count climbs: *Keep going → Great speed → LEGEND*.
5. **🧠 Quiz Time** — five Android questions with instant right/wrong feedback
   and a running score.
6. **🃏 Swipe Cards** — swipe left or right (or tap Next) to flip through
   animated cards with dot indicators.

Plus, in every app:

- **Animated gradient header** — colors breathe smoothly between the theme pair
- **Staggered entrance** — cards slide up one after another when a screen opens
- **Press feedback** — buttons shrink slightly when tapped
- **Custom adaptive launcher icon** — a “Hi!” speech bubble in the app's theme
  color, safe for circle / squircle / rounded-square masks
- **String resources** — greetings and labels live in `res/values/strings.xml`
- **Edge-to-edge UI** with system-bar insets handled in Kotlin

---

## 🧠 Layout Techniques Compared

| Concept | LinearLayout | RelativeLayout | ConstraintLayout |
| --- | --- | --- | --- |
| Arrangement | Views in one line — vertical or horizontal | Views positioned relative to the parent or siblings | Views connected by constraints on each side |
| Key attributes | `orientation`, `gravity`, `layout_gravity`, `layout_weight` | `layout_below`, `layout_centerInParent`, `layout_alignParentBottom` | `layout_constraintTop_toTopOf`, `layout_constraintStart_toStartOf`, percent width, chains |
| Hierarchy | Can nest for rows/columns | Flat for simple relations | Flat even for complex screens |
| Best for | Simple stacked forms and lists | Simple relative placement | Responsive, complex layouts with less nesting |
| In this project | Header + card stacked with gravity & weights | Card placed `layout_below` the header, footer pinned to parent bottom | Header and card constrained to parent start/end/top |

### Case Study requirements — where each is met

| Requirement | Where to see it |
| --- | --- |
| Three separate applications | `HelloWorldLinearLayout/`, `HelloWorldRelativeLayout/`, `HelloWorldConstraintLayout/` |
| Display “Hello World” | `HelloActivity` + `res/layout/activity_hello.xml` in each app |
| Button changes the displayed text | **Change Text** button — click handling in `HelloActivity.kt` |
| Gravity / weights / constraints | Each app's layout XML uses its technique's properties |
| `TextView` & `Button` | Every screen, styled from `Ui.kt` |
| String resources | `res/values/strings.xml` (`greeting_1` … `greeting_5`, labels) |
| Basic styling | Gradient headers, cards, rounded buttons, custom icon |

---

## 🛠️ Tech Stack

| Item | Detail |
| --- | --- |
| Language | Kotlin |
| IDE | Android Studio |
| UI | XML layouts + Material 3 |
| Build system | Gradle (Kotlin DSL) + version catalog |
| Android Gradle Plugin | 9.5.3 |
| Min SDK | 24 (Android 7.0) |
| Target / Compile SDK | 37 |

---

## 📂 Project Structure

```text
case-study-1-hello-world-variations/
├── HelloWorldLinearLayout/          # App 1 — LinearLayout (indigo)
├── HelloWorldRelativeLayout/        # App 2 — RelativeLayout (cyan)
├── HelloWorldConstraintLayout/      # App 3 — ConstraintLayout (orange)
│   ├── app/
│   │   ├── build.gradle.kts
│   │   └── src/
│   │       ├── main/
│   │       │   ├── AndroidManifest.xml
│   │       │   ├── java/module1/casestudy1/…/
│   │       │   │   ├── MainActivity.kt       # Enter-name start page
│   │       │   │   ├── HomeActivity.kt       # Activity menu
│   │       │   │   ├── HelloActivity.kt      # Hello World + Change Text
│   │       │   │   ├── TapGameActivity.kt    # 10-second tap game
│   │       │   │   ├── QuizActivity.kt       # Android quiz
│   │       │   │   ├── SwipeActivity.kt      # Swipe cards
│   │       │   │   └── Ui.kt                 # Shared styling & animation
│   │       │   └── res/
│   │       │       ├── layout/               # One XML per screen
│   │       │       ├── values/               # Strings, colors, themes
│   │       │       └── mipmap-*/             # Adaptive launcher icons
│   │       ├── test/                         # Unit tests
│   │       └── androidTest/                  # Instrumented tests
│   ├── gradle/                               # Wrapper + version catalog
│   ├── gradlew / gradlew.bat
│   └── settings.gradle.kts
└── docs/
    ├── banner.png
    ├── demo.gif / demo.mp4
    ├── icon-*.png                            # The three app icons
    └── screenshots/                          # App-flow preview screens
```

---

## ▶️ How to Run

1. Clone this repository:
   ```bash
   git clone https://github.com/rohithyalla718-pixel/case-study-1-hello-world-variations.git
   ```
2. Open **Android Studio** → **Open** → select one app folder, e.g.
   `HelloWorldConstraintLayout`.
3. Wait for **Gradle sync** to finish.
4. Connect a phone (USB debugging on) or start an emulator, then click the
   green **Run ▶** button.
5. Enter your name, tap **Start**, and try Hello World, Tap Game, Quiz Time
   and Swipe Cards.
6. Repeat with the other two app folders to compare the layout techniques —
   all three can be installed on the same phone at once.

---

## 🎓 Viva Points

- **What is a layout?** It decides where views (`TextView`, `Button`, …) are
  arranged on screen. The same Hello World UI is arranged three different ways here.
- **LinearLayout** stacks views in one direction; `layout_weight` shares extra
  space between children and `gravity` aligns content inside a view.
- **RelativeLayout** positions each view relative to the parent or a sibling,
  e.g. `layout_below="@id/headerCard"`.
- **ConstraintLayout** connects each view with constraints to the parent or
  other views, keeping the hierarchy flat and the layout responsive.
- **Click handling:** `button.setOnClickListener { … }` updates the
  `TextView` text and the tap counter in `HelloActivity.kt`.
- **String resources** keep text out of code (`@string/greeting_1`), which is
  also how an app gets translated later.
- **SharedPreferences** stores the entered name so the greeting survives
  closing and reopening the app.

---

<div align="center">

**Module 1 · Case Study 1** — built with Kotlin & Android Studio

</div>
