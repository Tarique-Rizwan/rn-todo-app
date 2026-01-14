# RN Todo App

A user-friendly and visually appealing todo list application developed using the React Native framework. This project aims to provide an efficient way to manage daily tasks on both iOS and Android platforms, while demonstrating best practices in mobile app development.

## Screenshots

<img width="270" height="575" alt="r1" src="https://github.com/user-attachments/assets/fd2cf8c8-e0c3-455e-bab5-652a53b7c94f" />

<img width="272" height="588" alt="r2" src="https://github.com/user-attachments/assets/27e916c3-798b-4c64-be68-224cf98dfabd" />

## Features ✨

*   **Cross-Platform Compatibility:** Supports both iOS and Android operating systems.
*   **Core Task Management:** Easily add, edit, delete, and mark tasks as complete.
*   **Persistent Storage:** Tasks are stored locally using AsyncStorage, ensuring data is saved even after the app is closed.
*   **Intuitive UI/UX:** A clean, minimalistic design for a smooth and engaging user experience.

## Technologies Used 🛠️

*   **React Native:** The core framework for building native mobile applications using JavaScript and TypeScript.
*   **[Storage]:** AsyncStorage.
*   **[Other Libraries]:** @expo/vector-icons and expo-checkbox.

## Getting Started 🚀

Follow these instructions to get the project up and running on your local machine:

1.  **Clone the repository:**
    ```bash
    git clone github.com
    cd rn-todo-app
    ```
2.  **Install dependencies:**
    ```bash
    npm install # or yarn install
    # For iOS development, also run:
    cd ios && pod install && cd ..
    ```
3.  **Run the application:**
    *   For Android:
        ```bash
        npx react-native run-android
        ```
    *   For iOS:
        ```bash
        npx react-native run-ios
        ```
    (Ensure you have the necessary environment set up, including Node.js, watchman, a JDK, Xcode, and Android Studio).

## Contributing 🤝

Contributions are welcome! If you find a bug or have a feature request, please open an issue or submit a pull request.
