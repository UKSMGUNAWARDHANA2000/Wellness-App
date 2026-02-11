# Android Studio Project Setup Guide

## Quick Setup Instructions

### 1. Create New Android Studio Project
1. Open Android Studio
2. Click "Create New Project"
3. Select "Empty Activity"
4. Configure project:
   - **Name**: WellnessApp
   - **Package**: com.wellnessapp
   - **Save location**: Choose your preferred directory
   - **Language**: Kotlin
   - **Minimum SDK**: API 24 (Android 7.0)
   - **Use legacy android.support libraries**: Unchecked

### 2. Copy Project Files
After creating the project, replace/add these files with the provided code:

#### App-level files:
- `app/build.gradle` - Dependencies and build configuration
- `app/src/main/AndroidManifest.xml` - App permissions and components

#### Source code files (create these directories if they don't exist):
```
app/src/main/java/com/wellnessapp/
├── MainActivity.kt
├── activities/
│   ├── HabitTrackerActivity.kt
│   ├── MoodJournalActivity.kt
│   ├── MoodChartActivity.kt
│   └── SettingsActivity.kt
├── adapters/
│   ├── HabitAdapter.kt
│   └── MoodAdapter.kt
├── models/
│   ├── Habit.kt
│   └── MoodEntry.kt
├── utils/
│   ├── PreferencesManager.kt
│   ├── HydrationReminderManager.kt
│   └── WellnessSensorManager.kt
├── receivers/
│   ├── HydrationReminderReceiver.kt
│   └── BootReceiver.kt
└── widgets/
    └── HabitWidgetProvider.kt
```

#### Resource files:
```
app/src/main/res/
├── layout/
│   ├── activity_main.xml
│   ├── activity_habit_tracker.xml
│   ├── activity_mood_journal.xml
│   ├── activity_mood_chart.xml
│   ├── activity_settings.xml
│   ├── item_habit.xml
│   ├── item_mood.xml
│   ├── dialog_add_mood.xml
│   └── habit_widget.xml
├── values/
│   ├── colors.xml
│   ├── strings.xml
│   ├── styles.xml
│   ├── bools.xml
│   └── widget_strings.xml
├── drawable/
│   ├── edittext_background.xml
│   ├── widget_background.xml
│   ├── ic_add.xml
│   ├── ic_arrow_forward.xml
│   ├── ic_check_circle.xml
│   ├── ic_habit_tracker.xml
│   ├── ic_mood_journal.xml
│   ├── ic_settings.xml
│   └── ic_water_drop.xml
├── menu/
│   ├── main_menu.xml
│   ├── habit_menu.xml
│   └── mood_menu.xml
└── xml/
    ├── backup_rules.xml
    ├── data_extraction_rules.xml
    └── habit_widget_info.xml
```

#### Root-level files:
- `build.gradle` (Project level)
- `gradle.properties`

### 3. Sync and Build
1. Click "Sync Now" when prompted after copying files
2. Wait for Gradle sync to complete
3. Resolve any import issues by pressing `Alt+Enter` on red-underlined imports
4. Build project (`Build > Make Project`)

### 4. Run the App
1. Connect an Android device or start an emulator
2. Click the green "Run" button
3. Select your target device
4. Wait for installation and launch

## File-by-File Instructions

If you prefer to create files manually, here's the step-by-step process:

### Step 1: Update build.gradle files
1. Replace `app/build.gradle` with the provided version
2. Replace root `build.gradle` with the provided version
3. Update `gradle.properties`
4. Sync project

### Step 2: Create package structure
1. In `app/src/main/java/com/wellnessapp/`, create folders:
   - `activities`
   - `adapters`
   - `models`
   - `utils`
   - `receivers`
   - `widgets`

### Step 3: Add source files
Create each `.kt` file with the provided code in the correct package.

### Step 4: Add resource files
1. Update `res/values/` files
2. Add new layout files in `res/layout/`
3. Add drawable resources in `res/drawable/`
4. Add menu files in `res/menu/`
5. Create `res/xml/` folder and add configuration files

### Step 5: Update AndroidManifest.xml
Replace the default manifest with the provided version.

## Common Issues and Solutions

### Gradle Sync Issues
- **Problem**: Dependencies not found
- **Solution**: Check internet connection and sync again

### Import Errors
- **Problem**: Red-underlined imports
- **Solution**: Press `Alt+Enter` and select "Import class"

### Build Errors
- **Problem**: Compilation errors
- **Solution**: Check that all files are in correct packages

### Runtime Issues
- **Problem**: App crashes on startup
- **Solution**: Check AndroidManifest.xml for correct activity declarations

## Verification Checklist

Before running, ensure:
- [ ] All files are copied correctly
- [ ] Package names match folder structure
- [ ] Gradle sync completed successfully
- [ ] No compilation errors
- [ ] AndroidManifest.xml includes all activities
- [ ] Target SDK is API 24 or higher

## Running on Different Devices

### Phone Testing
- Test in portrait and landscape modes
- Verify UI scaling on different screen sizes

### Tablet Testing  
- Ensure layouts adapt properly
- Test landscape mode functionality

### Emulator Setup
If using emulator:
1. Create AVD with API 24+
2. Allocate sufficient RAM (4GB recommended)
3. Enable hardware acceleration

## Additional Notes

- The app requires minimum API 24 (Android 7.0)
- Permissions will be requested at runtime
- Widget functionality requires adding to home screen manually
- Chart features require MPAndroidChart library (included in dependencies)

## Support

If you encounter issues:
1. Clean and rebuild project (`Build > Clean Project`, then `Build > Rebuild Project`)
2. Invalidate caches (`File > Invalidate Caches and Restart`)
3. Check that all dependencies are properly synced
4. Verify Android SDK is up to date

This setup guide will help you get the Wellness App running in Android Studio successfully!