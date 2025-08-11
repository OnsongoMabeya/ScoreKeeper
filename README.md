# ScoreKeeper

ScoreKeeper is an iOS application that helps users keep track of game scores. It's a simple, intuitive app built with SwiftUI that allows users to manage and track scores for various games.

## Features

- Track scores for multiple players
- Beautiful and intuitive user interface
- Real-time score updates
- Easy-to-use controls for incrementing and decrementing scores
- Support for both light and dark mode

## Technical Details

- Built with SwiftUI
- Targets iOS 14.0+
- Uses MVVM architecture
- Implements Core Data for data persistence

## Project Structure

```
ScoreKeeper/
├── Models/
│   ├── Game+CoreDataClass.swift
│   ├── Game+CoreDataProperties.swift
│   ├── Player+CoreDataClass.swift
│   └── Player+CoreDataProperties.swift
├── Views/
│   ├── ContentView.swift
│   ├── GameView.swift
│   └── PlayerView.swift
├── ViewModels/
│   └── GameViewModel.swift
└── Persistence/
    ├── Persistence.swift
    └── ScoreKeeper.xcdatamodeld
```

## Requirements

- iOS 14.0 or later
- Xcode 12.0 or later
- Swift 5.0 or later

## Installation

1. Clone the repository
2. Open ScoreKeeper.xcodeproj in Xcode
3. Build and run the project

## License

This project is available under the MIT license. See the LICENSE file for more info.
