<div align="center">

# GitHub Follower Finder

### Explore GitHub profiles. Discover followers. Keep your favorites close.

A native iOS app built with **Swift and UIKit** that lets you search GitHub users, browse their followers, explore profiles, and save favorite accounts for quick access.

![Swift](https://img.shields.io/badge/Swift-5-F05138?style=for-the-badge&logo=swift&logoColor=white)
![UIKit](https://img.shields.io/badge/UIKit-Native%20iOS-0A84FF?style=for-the-badge&logo=apple&logoColor=white)
![iOS](https://img.shields.io/badge/iOS-13.2%2B-222222?style=for-the-badge&logo=apple&logoColor=white)
![GitHub API](https://img.shields.io/badge/GitHub-REST%20API-181717?style=for-the-badge&logo=github&logoColor=white)

</div>

---

## Overview

**GitHub Follower Finder** is an iPhone application for exploring GitHub accounts through a clean, native interface. Search for a username, browse their followers in a grid, inspect account details, and save profiles you want to revisit.

Built as a **2020 iOS development project**, it highlights programmatic UIKit layouts, API integration, asynchronous image loading, local persistence, and reusable UI components.

## App preview

> **Screenshots coming soon.** Add actual simulator screenshots to `screenshots/` and replace this note with the gallery below.

<!-- Uncomment after adding your screenshots:
<div align="center">
  <img src="screenshots/search.png" alt="GitHub username search screen" width="220" />
  <img src="screenshots/followers.png" alt="Paginated followers grid" width="220" />
  <img src="screenshots/profile.png" alt="GitHub user profile details" width="220" />
  <img src="screenshots/favorites.png" alt="Saved GitHub favorites" width="220" />
</div>
-->

## Features

| | Feature | Details |
|:--:|---|---|
| 🔎 | **Username search** | Look up a GitHub account and navigate to its followers. |
| 👥 | **Follower browser** | Explore followers in a three-column collection view. |
| ♾️ | **Pagination** | Load additional followers as you scroll, 100 per API page. |
| 🔍 | **Local filtering** | Filter the currently loaded followers by username. |
| 👤 | **Profile details** | View biography, location, repository and gist counts, follower statistics, and join date. |
| 🌐 | **GitHub profile links** | Open a user's GitHub profile in an in-app Safari view. |
| ⭐ | **Favorites** | Save and remove favorite users locally using `UserDefaults`. |
| 🌗 | **Adaptive appearance** | Uses system colors and light/dark appearance assets. |
| 🧩 | **Custom UI states** | Reusable loading indicators, alerts, and empty-state views. |

## Technical highlights

### Native UIKit, built programmatically

The app uses **UIKit**, **Auto Layout**, and reusable custom UI classes for buttons, labels, text fields, avatar images, table cells, and view controllers. A tab-based navigation structure separates search from saved favorites.

### Asynchronous networking and decoding

A dedicated `NetworkManager` uses `URLSession` to fetch data from the public **GitHub REST API**, decodes responses with `Codable`, and returns typed results through `Result` completion handlers.

```text
GitHub username
     │
     ▼
SearchVC → FollowerListVC ──→ NetworkManager ──→ GitHub REST API
                  │                 │
                  ▼                 ▼
          UserInfoVC          Codable models
                  │
                  ├── Open GitHub profile
                  └── Browse user's followers

FavoritesListVC ←→ PersistenceManager ←→ UserDefaults
```

### Smooth follower browsing

The follower screen uses a **diffable collection-view data source** to apply updated snapshots as results load. It supports search within fetched results and fetches more pages when the user scrolls to the bottom.

### Image caching

Profile avatars load asynchronously and are stored in an in-memory **`NSCache`**, reducing repeated image downloads during navigation.

### Local favorites

Saved users are encoded as JSON, stored with `UserDefaults`, and decoded when the favorites screen opens. Duplicate favorites are detected before saving.

## Built with

| Area | Technology |
|---|---|
| Language | Swift 5 |
| UI | UIKit, Auto Layout, `UICollectionViewDiffableDataSource`, `UITableView` |
| Networking | `URLSession`, GitHub REST API |
| Models | `Codable`, `JSONDecoder`, `Result` |
| Caching | `NSCache` |
| Local storage | `UserDefaults`, `JSONEncoder` / `JSONDecoder` |
| Navigation | `UINavigationController`, `UITabBarController`, `SFSafariViewController` |
| Project | Xcode; iOS 13.2 deployment target |

## Getting started

### Requirements

- A Mac with Xcode and an iOS simulator (or an iPhone configured for development)
- Network access for requests to the GitHub API

### Run the app

1. Clone the repository:

   ```bash
   git clone https://github.com/Lubiware/Github-Follower-Finder.git
   ```

2. Open `GHFollowers.xcodeproj` in Xcode.
3. Select the `GHFollowers` scheme and an iPhone simulator.
4. Build and run the project.
5. Search for a GitHub username to explore their followers.

> **Legacy project note:** This app was developed in 2020 and targets iOS 13.2. You may need to make minor project adjustments to build it with a modern version of Xcode. The current repository has not been verified against the latest iOS SDK.

## Repository structure

```text
GHFollowers/
├── Screens/                 # Search, followers, user details, favorites
├── Managers/                # GitHub networking and local persistence
├── Model/                   # Follower and user data models
├── Custom Views/            # Reusable controls, cells, and UI components
├── Extension/               # UIKit and date helpers
├── Utilities/               # Constants, error types, layout helpers
└── Support/                 # App lifecycle and asset catalog
GHFollowers.xcodeproj/       # Xcode project
```

## Notes & limitations

- The app uses GitHub's public, unauthenticated API endpoints. **Rate limits apply** and can affect requests.
- Follower search filters **already-loaded results**, not every follower on GitHub.
- Favorites are stored **locally on the device**, not synchronized to a GitHub account.
- This repository is a historical portfolio project; no automated test target was found in the current repository.

## About this project

This project demonstrates foundational iOS engineering skills: building a native interface without Storyboards for the main application screens, integrating a live API, handling asynchronous data, organizing reusable components, and managing local state.

**Developer:** [Ross Lubinski](https://github.com/Lubiware)  
**Repository:** [Lubiware/Github-Follower-Finder](https://github.com/Lubiware/Github-Follower-Finder)

---

<div align="center"><sub>Built with Swift, UIKit, and curiosity about the GitHub community.</sub></div>
