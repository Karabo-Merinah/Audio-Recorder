# Audio Journal

Audio Journal is an offline mobile audio recording application developed using React Native, Expo and TypeScript. The application allows users to record, play, organise and manage voice recordings directly on their devices without requiring an internet connection for its core functionality.

## APK Download

Download and install the Android application using the link below:

[Download APK](https://drive.google.com/drive/folders/1SfmeXDYzwdXYDU7W0kkLt0eXzEVJhvMQ?usp=sharing)

## Features

- **Audio Recording:** Record audio using the device's microphone.
- **Recording Controls:** Start, pause, resume and stop audio recordings.
- **Recording Timer:** Display the duration of an active recording.
- **Audio Playback:** Play, pause and resume saved recordings.
- **Recording Management:** View, rename and delete saved recordings.
- **Search:** Find recordings by name.
- **Local Storage:** Store audio files and recording information locally.
- **Empty States:** Display illustrations and helpful messages when no recordings or search results are available.
- **Help and Support:** Provide instructions for using the application.
- **Privacy:** Display information about microphone permissions and local data storage.
- **About:** Display application information and key features.
- **Feedback:** Allow users to submit feedback through their email application.
- **Offline Functionality:** Record, play and manage audio without an internet connection.

## Technologies Used

 React Native | Mobile application development 


 Expo | Application development and testing


 TypeScript | Type safety and application logic 


 Expo Router | Screen navigation and routing 


 Expo Audio | Audio recording and playback 


 Expo FileSystem | Permanent audio file storage


 AsyncStorage | Storage of recording information 


 Lucide React Native | Application icons 


 StyleSheet | Component styling and layout 

## Application Screens

### Home Screen

Displays saved recordings, recording names, dates and durations. Users can play, search, rename and delete their recordings.

### Recording Screen

Allows users to start, pause, resume and stop audio recordings while displaying a recording timer.

### Settings Screen

Provides access to Help and Support, Privacy, About Audio Journal and Send Feedback.

## Components


 Header | Displays the application name, logo, search button and add recording button. |


 BottomNavigation | Provides navigation between the Home, Recording and Settings screens. |


 VoiceNoteLayout | Displays individual recording cards and provides playback, rename and delete functionality. 


 Modal | Displays help, privacy and application information. 


FlatList | Displays saved and filtered recordings. 


 Pressable | Handles user interactions with buttons and icons. 


 TextInput | Accepts search terms and updated recording names. 


 SafeAreaView | Positions content within the device's safe display area. 


 ScrollView | Allows users to scroll through 
 settings and modal content. 



## Installation and Setup

1. Clone the repository.

```bash
git https://github.com/Karabo-Merinah/Audio-Recorder.git
```

2. Navigate to the project directory.

```bash
cd audio-recorder
```

3. Install the required dependencies.

```bash
npm install
```

4. Start the Expo development server.

```bash
npx expo start
```

5. Scan the QR code using Expo Go or run the application on a supported emulator.

## Data Storage

The application uses Expo FileSystem to store recorded audio files in the application's document directory.

AsyncStorage is used to store recording information, including:

- Recording ID
- Recording name
- Recording duration
- Recording date and time
- Audio file path

This allows saved recordings to remain available after closing and reopening the application.


### App preview

## Home page

![Home page](./home_page.png)

## Empty state home page

![Empty state home page](./empty_state.png)

## Recording page 

![Record page](./record_page.png)

## Renaming recording

![Renaming recording](./renaming_recording.png)

## Confirmation dialog to delete recording

![Confirm delete recording](./confirm_delete.png)

## Settings page 

![Settings page](./settings_page.png)



## What I Have Learnt

Throughout the development of this application, I gained practical experience in:

- Recording and playing audio using Expo Audio.
- Requesting and handling microphone permissions.
- Implementing dynamic recording and playback timers.
- Managing audio files using Expo FileSystem.
- Persisting application data using AsyncStorage.
- Implementing CRUD operations for audio recordings.
- Using React hooks to manage component state.
- Implementing navigation using Expo Router.
- Creating reusable React Native components.
- Implementing search and filtering functionality.
- Creating modals and confirmation dialogs.
- Handling errors and providing user feedback.
- Opening external applications using React Native Linking.
- Designing user-friendly mobile interfaces using StyleSheet.
- Debugging and resolving React Native rendering errors.


## Future Improvements

- Cloud backup and synchronisation.
- Audio sharing and exporting.
- Recording categories.
- Dynamic audio waveform visualisation.
- Dark mode support.

## Privacy

Audio recordings are stored locally on the user's device. Microphone permission is required to create recordings.

The core application functions do not require an internet connection. Sending feedback requires an email application and an internet connection to deliver the message.