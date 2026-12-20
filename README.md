<p align="center"><img src="assets/icon.png" width="120" alt="Phenofit icon"></p>

<h1 align="center">Phenofit</h1>

<p align="center">An iPhone and Apple Watch app that brings lifting, running, food, sleep and body goals into one place.</p>

I built Phenofit to replace the separate apps I used for workout logging and recovery. It's written in Swift and SwiftUI, with Claude as my coding assistant, and three friends have been using it for 2 months.

> **The source code is private.** This page shows what the app does. Recruiters and reviewers can ask for access at wafi.als@student.mahidol.edu.

<p align="center">
  <img src="assets/workout.png" width="200" alt="Logging a workout with supersets and warm-up sets">
  <img src="assets/add-meal.png" width="200" alt="Adding a meal by description, photo or barcode">
  <img src="assets/food.png" width="200" alt="Daily calorie and macro totals">
  <img src="assets/muscle-map.png" width="200" alt="Weekly muscle map of working sets">
</p>
<p align="center">
  <img src="assets/home.png" width="200" alt="Home screen with weekly streak, injury check-in and next workout">
  <img src="assets/workout-summary.png" width="260" alt="Finished workout with time, volume, sets and a gym photo">
  <img src="assets/body.png" width="200" alt="Bodyweight trend against the weekly goal">
</p>

## Features

### Strength training
- Routines grouped in folders by place (main gym, home, uni gym), with supersets, warm-up sets and a rest timer that shows on the lock screen.
- Double progression sets each session's targets automatically. Estimated one-rep maxes (Epley), personal records and strength levels against published standards.
- Spots lifts that have stopped improving, with the likeliest reasons and one thing to try.
- Injury-aware training: pain check-ins, a daily traffic light for the injured area and a step-by-step return plan.
- Imports workout history from Hevy, Strong, Liftoff, FitNotes and other loggers' CSV exports.

### Running
- Weekly run plans with race taper, sent to the Apple Watch Workout app as scheduled workouts.
- Running level from your predicted 5K time, and hard runs recognised as time trials.

### Food and body goals
- AI food logging: describe or photograph a meal, scan a barcode, or say "Log food in Phenofit" to Siri, and the app estimates calories and macros, then corrects items whose calories don't match their macros.
- A calorie target that adjusts each week from your logged food and weight in Apple Health.
- A projected date for reaching your body-fat goal, with a range, plus progress photos and an AI physique review.

### Sleep and recovery
- A smart alarm on the Apple Watch that aims to wake you in light sleep, backed up by a real iPhone alarm.
- A morning summary when last night's sleep reaches Apple Health, and bedtime reminders that pay back part of recent sleep debt.

### AI coach
- A chat coach, powered by Claude, that drafts changes to routines, runs and goals as cards you approve or reject item by item.
- Weekly check-ins that suggest next week's changes, with the reason for each.
- Shows what each AI reply cost.

### Apple Watch and widgets
- Watch app for logging sets, with the Digital Crown for reps and weight.
- Watch complication and iPhone home-screen widgets.

## Built with

Swift · SwiftUI · HealthKit · WidgetKit · ActivityKit (lock-screen rest timer) · WatchConnectivity · WorkoutKit · AlarmKit · App Intents (Siri) · Swift Charts · Claude API

## Credits

- Strength standards from [Strength Level](https://strengthlevel.com); running standards from [Running Level](https://runninglevel.com).
- Body outlines adapted from [react-native-body-highlighter](https://github.com/HichamELBSI/react-native-body-highlighter).
