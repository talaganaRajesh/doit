# DoIt - Smart Task Alarm App

A React Native mobile app that combines to-do lists with alarm functionality. Set task reminders that actually ring like an alarm!

## Features

- ⏰ Create task alarms with custom times
- 📝 Optional task titles
- 🔔 Real notification alarms (not just silent notifications)
- ✅ Mark tasks as complete
- 🗑️ Delete tasks
- 📱 Works on both iOS and Android
- 💾 Persistent storage using AsyncStorage

## Getting Started

### Prerequisites

- Node.js (v14 or higher)
- Expo CLI
- iOS Simulator or Android Emulator (or Expo Go app on your phone)

### Installation

1. Install dependencies:
```bash
npm install
```

2. Start the development server:
```bash
npm start
```

3. Run on your preferred platform:
```bash
npm run ios     # For iOS
npm run android # For Android
```

## How to Use

1. **Add a Task**: Tap the blue "+" button at the bottom right
2. **Enter Details**: 
   - Add a task name (optional)
   - Select date and time
   - Tap "Save Task"
3. **Manage Tasks**:
   - View all tasks in the main screen
   - Tap checkmark to complete a task
   - Tap trash icon to delete a task
4. **Receive Alarms**: When the scheduled time arrives, you'll get a notification with sound

## Tech Stack

- **Framework**: React Native with Expo
- **UI Library**: React Native Paper
- **Navigation**: Expo Router
- **Storage**: AsyncStorage
- **Notifications**: Expo Notifications
- **Date Handling**: date-fns

## Project Structure

```
├── app/                    # Expo Router screens
│   ├── (tabs)/            # Tab navigation
│   │   ├── index.tsx      # Home screen with task list
│   │   └── _layout.tsx    # Tab layout
│   └── _layout.tsx        # Root layout
├── components/            # Reusable components
│   ├── add-task-modal.tsx # Modal for adding tasks
│   └── task-card.tsx      # Task list item component
├── storage/              # Data persistence
│   └── taskStorage.ts    # AsyncStorage operations
├── types/                # TypeScript types
│   └── task.ts           # Task interface
├── utils/                # Utility functions
│   ├── notificationManager.ts  # Notification scheduling
│   └── timeUtils.ts      # Time formatting helpers
└── assets/               # Images and sounds
```

## Permissions

The app requires the following permissions:
- **Notifications**: To display alarm notifications
- **Exact Alarms** (Android): To trigger alarms at precise times

## Development

Built with ❤️ using:
- React Native 0.81
- Expo SDK 54
- TypeScript

## License

MIT