# Catch The Kenny

Catch The Kenny is a small Android game. Kenny moves to a random cell, and the player taps him to score before a 10-second timer ends.

## Features

- 10-second round
- Kenny changes position every 500 milliseconds
- Score increases on a successful tap
- The round stops when the timer ends
- The player can start again

## Technologies

- Java
- Android SDK
- GridLayout
- ConstraintLayout
- Material Components
- `CountDownTimer` and `Handler`

The module compiles with Java 11.

## Requirements

- Android Studio
- JDK 11
- Android SDK

## Installation

```bash
git clone https://github.com/AliMukhtarli/CatchTheKenny.git
cd CatchTheKenny
```

Open the folder in Android Studio, sync Gradle, and run the `app` configuration.

## Usage

1. Start a round.
2. Tap Kenny as he moves.
3. When the timer ends, read the score and start again.

## Project structure

```text
app/              Android application module
gradle/           Gradle wrapper
build.gradle
settings.gradle
```
