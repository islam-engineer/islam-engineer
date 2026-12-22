<div align="center">

<p>
<picture>
  <source media="(max-width: 600px)" srcset="assets/header-mobile.svg" />
  <img src="assets/header.svg" width="100%" alt="Muhammad Islam, Senior Android Engineer. I build apps and open-source tools that stay fast on low-end phones. The phone shows my projects MorphBar, AdPolicyGuard and Android18ReadyCheck." />
</picture>
</p>

[![Email](https://img.shields.io/badge/Email-073042?style=for-the-badge&logo=gmail&logoColor=3DDC84)](mailto:mislamappdeveloper@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-073042?style=for-the-badge)](https://linkedin.com/in/muhammad-islam-yaqoob)
[![GitHub](https://img.shields.io/badge/GitHub-073042?style=for-the-badge&logo=github&logoColor=3DDC84)](https://github.com/islam-engineer?tab=repositories)

</div>

I'm a Senior Android Engineer from Faisalabad, Pakistan. I build native Android apps and open-source libraries with
**Kotlin** and **Jetpack Compose**. I keep them smooth on low-end phones, and I measure it instead of guessing.

<p>
<picture>
  <source media="(max-width: 600px)" srcset="assets/numbers-mobile.svg" />
  <img src="assets/numbers.svg" width="100%" alt="MorphBar: 587 → 71 composables run per tab switch on a low-end Android 8.1 phone, and 64 bottom bar styles. AdPolicyGuard: 23 AdMob policy, mediation and performance checks. Android18ReadyCheck: 5 Android 18 breaking changes found, even inside your SDKs." />
</picture>
</p>

## Open source

<a href="https://github.com/islam-engineer/MorphBar"><img align="right" hspace="12" vspace="8" width="24%" src="https://raw.githubusercontent.com/islam-engineer/MorphBar/main/docs/images/demo.gif" alt="MorphBar demo: the bottom bar morphing between styles" /></a>

### [MorphBar](https://github.com/islam-engineer/MorphBar)

**Animated bottom navigation bar for Jetpack Compose.**

64 styles, including glass, neon, neumorphic, notches, islands and a radial menu, built from three swappable parts.
Animations run in the draw phase, so on a low-end phone a tab switch recomposes the bar in **1 frame**
([see the benchmark](https://github.com/islam-engineer/MorphBar/blob/main/docs/performance.md)).

```kotlin
implementation("com.github.islam-engineer.MorphBar:morphbar-presets:0.2.2")
```

[![MorphBar stars](https://img.shields.io/github/stars/islam-engineer/MorphBar?style=flat-square&logo=github&label=stars&labelColor=073042&color=3DDC84)](https://github.com/islam-engineer/MorphBar/stargazers)
[![MorphBar version on JitPack](https://img.shields.io/jitpack/version/com.github.islam-engineer/MorphBar?style=flat-square&label=JitPack&labelColor=073042&color=3DDC84)](https://jitpack.io/#islam-engineer/MorphBar)
![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-073042?style=flat-square&logo=jetpackcompose&logoColor=4285F4)
<br clear="both" />

<a href="https://github.com/islam-engineer/AdPolicyGuard"><img align="right" hspace="12" vspace="8" width="20%" src="https://raw.githubusercontent.com/islam-engineer/AdPolicyGuard/main/docs/images/demo.gif" alt="AdPolicyGuard demo: a banner under a button turns the badge red, and the report shows how to fix it" /></a>

### [AdPolicyGuard](https://github.com/islam-engineer/AdPolicyGuard)

**Catches AdMob policy violations before Google does.**

A debug-only library that finds risky ad placements, ad request and mediation problems, and ANRs while you test. You get
an annotated screenshot and a fix for every rule, plus a 0–100 risk score and an HTML report. Works with Views, Compose
and the GMA Next-Gen SDK.

```kotlin
debugImplementation("com.github.islam-engineer.AdPolicyGuard:guard:0.2.0")
```

[![AdPolicyGuard stars](https://img.shields.io/github/stars/islam-engineer/AdPolicyGuard?style=flat-square&logo=github&label=stars&labelColor=073042&color=3DDC84)](https://github.com/islam-engineer/AdPolicyGuard/stargazers)
[![AdPolicyGuard version on JitPack](https://img.shields.io/jitpack/version/com.github.islam-engineer/AdPolicyGuard?style=flat-square&label=JitPack&labelColor=073042&color=3DDC84)](https://jitpack.io/#islam-engineer/AdPolicyGuard)
![AdMob](https://img.shields.io/badge/AdMob-073042?style=flat-square&logo=googleadmob&logoColor=EA4335)
<br clear="both" />

<a href="https://github.com/islam-engineer/Android18ReadyCheck"><img align="right" hspace="12" vspace="8" width="34%" src="https://raw.githubusercontent.com/islam-engineer/Android18ReadyCheck/main/docs/images/terminal.png" alt="Android18ReadyCheck terminal output: each problem with its library, class, line and fix" /></a>

### [Android18ReadyCheck](https://github.com/islam-engineer/Android18ReadyCheck)

**Finds code Android 18 (API 38) breaks, in your app and in every SDK inside it.**

A Gradle plugin that reads the compiled classes of your release build and tells you which library has the problem, where
it is and how to fix it ([setup guide](https://github.com/islam-engineer/Android18ReadyCheck#install)).

```kotlin
id("io.github.islam-engineer.android18check") version "0.2.0"
```

[![Android18ReadyCheck stars](https://img.shields.io/github/stars/islam-engineer/Android18ReadyCheck?style=flat-square&logo=github&label=stars&labelColor=073042&color=3DDC84)](https://github.com/islam-engineer/Android18ReadyCheck/stargazers)
[![Android18ReadyCheck version on JitPack](https://img.shields.io/jitpack/version/com.github.islam-engineer/Android18ReadyCheck?style=flat-square&label=JitPack&labelColor=073042&color=3DDC84)](https://jitpack.io/#islam-engineer/Android18ReadyCheck)
![Gradle plugin](https://img.shields.io/badge/Gradle%20plugin-073042?style=flat-square&logo=gradle&logoColor=white)
<br clear="both" />

Each project is quick to add and documents its limits openly.

## What I can help with

- **Compose performance:** recomposition, draw-phase animation and stability.
- **Ads that earn without policy strikes:** AdMob, mediation (AppLovin, Liftoff, Pangle, InMobi, Mintegral, Moloco),
  Remote Config, placement policy, fill rate and ANRs from ad SDKs.
- **Clean architecture:** MVI, clear module boundaries and code the next developer can read.
- **Publishing Android libraries:** JitPack and Maven Central.
- **Multiplatform:** I'm going deeper into Kotlin Multiplatform and Compose Multiplatform right now.

## Tech stack

<table>
  <tr>
    <td><b>Languages</b></td>
    <td>
      <a href="https://kotlinlang.org/"><img src="https://img.shields.io/badge/Kotlin-073042?style=flat-square&logo=kotlin&logoColor=A97BFF" alt="Kotlin" /></a>
      <a href="https://www.java.com/"><img src="https://img.shields.io/badge/Java-073042?style=flat-square&logo=openjdk&logoColor=F89820" alt="Java" /></a>
      <a href="https://www.python.org/"><img src="https://img.shields.io/badge/Python-073042?style=flat-square&logo=python&logoColor=FFD43B" alt="Python" /></a>
    </td>
  </tr>
  <tr>
    <td><b>Android and multiplatform</b></td>
    <td>
      <a href="https://developer.android.com/"><img src="https://img.shields.io/badge/Android-073042?style=flat-square&logo=android&logoColor=3DDC84" alt="Android" /></a>
      <a href="https://developer.android.com/jetpack/compose"><img src="https://img.shields.io/badge/Jetpack%20Compose-073042?style=flat-square&logo=jetpackcompose&logoColor=4285F4" alt="Jetpack Compose" /></a>
      <a href="https://kotlinlang.org/docs/multiplatform.html"><img src="https://img.shields.io/badge/Kotlin%20Multiplatform-073042?style=flat-square&logo=kotlin&logoColor=A97BFF" alt="Kotlin Multiplatform" /></a>
      <a href="https://www.jetbrains.com/compose-multiplatform/"><img src="https://img.shields.io/badge/Compose%20Multiplatform-073042?style=flat-square&logo=jetpackcompose&logoColor=4285F4" alt="Compose Multiplatform" /></a>
      <a href="https://kotlinlang.org/docs/coroutines-overview.html"><img src="https://img.shields.io/badge/Coroutines%20%26%20Flow-073042?style=flat-square&logo=kotlin&logoColor=A97BFF" alt="Coroutines and Flow" /></a>
      <a href="https://insert-koin.io/"><img src="https://img.shields.io/badge/Koin-073042?style=flat-square" alt="Koin" /></a>
      <a href="https://ktor.io/"><img src="https://img.shields.io/badge/Ktor-073042?style=flat-square&logo=ktor&logoColor=white" alt="Ktor" /></a>
      <a href="https://developer.android.com/training/data-storage/room"><img src="https://img.shields.io/badge/Room-073042?style=flat-square&logo=sqlite&logoColor=4FC3F7" alt="Room" /></a>
    </td>
  </tr>
  <tr>
    <td><b>Monetization and backend</b></td>
    <td>
      <a href="https://admob.google.com/"><img src="https://img.shields.io/badge/AdMob-073042?style=flat-square&logo=googleadmob&logoColor=EA4335" alt="AdMob" /></a>
      <a href="https://firebase.google.com/"><img src="https://img.shields.io/badge/Firebase-073042?style=flat-square&logo=firebase&logoColor=F4B400" alt="Firebase" /></a>
      <a href="https://www.appsflyer.com/"><img src="https://img.shields.io/badge/AppsFlyer-073042?style=flat-square" alt="AppsFlyer" /></a>
      <a href="https://www.mysql.com/"><img src="https://img.shields.io/badge/MySQL-073042?style=flat-square&logo=mysql&logoColor=white" alt="MySQL" /></a>
    </td>
  </tr>
  <tr>
    <td><b>Build, test and ship</b></td>
    <td>
      <a href="https://gradle.org/"><img src="https://img.shields.io/badge/Gradle-073042?style=flat-square&logo=gradle&logoColor=white" alt="Gradle" /></a>
      <a href="https://github.com/features/actions"><img src="https://img.shields.io/badge/GitHub%20Actions-073042?style=flat-square&logo=githubactions&logoColor=2088FF" alt="GitHub Actions" /></a>
      <a href="https://jitpack.io/"><img src="https://img.shields.io/badge/JitPack-073042?style=flat-square" alt="JitPack" /></a>
      <a href="https://central.sonatype.com/"><img src="https://img.shields.io/badge/Maven%20Central-073042?style=flat-square&logo=apachemaven&logoColor=E8505B" alt="Maven Central" /></a>
      <a href="https://junit.org/"><img src="https://img.shields.io/badge/JUnit-073042?style=flat-square&logo=junit5&logoColor=25A162" alt="JUnit" /></a>
      <a href="https://robolectric.org/"><img src="https://img.shields.io/badge/Robolectric%20%26%20Roborazzi-073042?style=flat-square" alt="Robolectric and Roborazzi" /></a>
      <a href="https://git-scm.com/"><img src="https://img.shields.io/badge/Git-073042?style=flat-square&logo=git&logoColor=F05032" alt="Git" /></a>
      <a href="https://www.docker.com/"><img src="https://img.shields.io/badge/Docker-073042?style=flat-square&logo=docker&logoColor=2496ED" alt="Docker" /></a>
      <a href="https://developer.android.com/studio"><img src="https://img.shields.io/badge/Android%20Studio-073042?style=flat-square&logo=androidstudio&logoColor=3DDC84" alt="Android Studio" /></a>
    </td>
  </tr>
</table>

## GitHub activity

<!-- The cards are drawn by .github/workflows/profile-cards.yml into profile-summary-card-output/ once a day.
     The snake is drawn by .github/workflows/snake.yml into the "output" branch. -->
<div align="center">

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/islam-engineer/islam-engineer/output/github-snake-dark.svg" />
  <img src="https://raw.githubusercontent.com/islam-engineer/islam-engineer/output/github-snake.svg" width="100%" alt="Snake eating my contributions" />
</picture>
</p>

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="profile-summary-card-output/github_dark/0-profile-details.svg" />
  <img src="profile-summary-card-output/github/0-profile-details.svg" width="66%" alt="Contributions over the last year" />
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="profile-summary-card-output/github_dark/2-most-commit-language.svg" />
  <img src="profile-summary-card-output/github/2-most-commit-language.svg" width="32%" alt="Top languages by commit" />
</picture>
</p>

Questions about one of these projects? Open an issue on it or [email me](mailto:mislamappdeveloper@gmail.com).

![Profile views](https://komarev.com/ghpvc/?username=islam-engineer&label=Profile+views&color=073042&style=flat-square)

</div>
