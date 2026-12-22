<div align="right">

**English** · [Bahasa Indonesia](README.id.md)

</div>

# Bioskopin: cinema ticket booking app

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](#tech-stack)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](#tech-stack)

Bioskopin lets a moviegoer browse what is showing, pick a date and showtime, pay and see an invoice. Tabs separate the current billboard from coming-soon films.

**Product form:** a mobile app for Android and iOS. It is a UI study with sample films, not a ticketing service.

## Table of contents

- [Background](#background)
- [Features](#features)
- [Architecture](#architecture)
- [Tech stack](#tech-stack)
- [Testing](#testing)
- [Status](#status)
- [Getting started](#getting-started)
- [Author](#author)

## Background

A cinema app has a short, linear path from poster to ticket. This project practises that path in Flutter, with a dotted-line ticket stub and a bottom bar for theaters, food and profile.

## Features

**Films**
- Billboard and Coming Soon tabs.
- Movie page with poster and details.

**Booking**
- Date and showtime selection.
- Payment screen.
- Invoice styled as a ticket stub.

## Architecture

```mermaid
flowchart LR
    U["User"] --> S["Flutter screens"]
    S --> W["Shared widgets and theme"]
    S --> D["Sample data in Dart<br/>no back end"]
```

## Tech stack

| Layer | Technology |
| --- | --- |
| Language and framework | Flutter, Dart (SDK `>=3.0.2 <4.0.0`) |
| Interface | Google Fonts |

## Testing

No project tests yet. The only test is the counter test that `flutter create` generates, and it does not match this app.

## Status

A UI slicing project for practice and portfolio. Screens run on static sample data: there is no back end, real sign-in or payment, and the code is not production ready.

## Getting started

### Requirements

- Flutter 3.10 or a later 3.x release (Dart SDK `>=3.0.2 <4.0.0`)

### Run

```bash
git clone https://github.com/Rizky28eka/bioskopin.git
cd bioskopin
flutter pub get
flutter run
```

## Author

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)
