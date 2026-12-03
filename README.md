
⚡ KeyQuest: Reflex Arena
KeyQuest is a fast-paced, neon-themed reflex game built with Python and Kivy. Test your speed by tapping the target letter before the 30-second timer runs out.
A student project built for learning, experimentation, and mobile game development.
🎮 Gameplay
Tap Start Game.
A target letter appears on the screen.
Tap the matching letter from the on-screen keyboard.
Earn 10 points for every correct answer.
Beat the 30-second countdown and try to improve your score.
✨ Features
Neon-inspired arcade interface
Touchscreen controls for Android phones
Random target letters: A, S, D, F, J, K, L
30-second game rounds
Score tracking
Accuracy percentage
Miss counter
Average reaction-time summary
Restart and replay support
🛠️ Built With
Python
Kivy – cross-platform Python UI framework
Buildozer – Android packaging
📁 Project Structure
KeyQuest/
├── keyquest/
│   ├── main.py
│   ├── buildozer.spec
│   └── assets/
│       └── icon.png
├── .github/
│   └── workflows/
│       └── android-apk.yml
├── README.md
└── FREE_APK_BUILD_GUIDE.md
▶️ Run on a Computer
Install Python 3.10 or newer, then install Kivy:
python -m pip install kivy
Run the game:
cd keyquest
python main.py
📱 Build the Android APK for Free
This repository includes a GitHub Actions workflow to build a debug APK in GitHub's cloud environment.
Push the project files to your GitHub repository.
Open the repository's Actions tab.
Select Build KeyQuest Android APK.
Click Run workflow.
Wait for the workflow to complete successfully.
Open the completed workflow run and download the KeyQuest-Android-APK artifact.
The artifact contains the Android APK for testing and direct sharing.
For detailed instructions, see FREE_APK_BUILD_GUIDE.md.
🔒 Privacy
KeyQuest is a standalone reflex game. It does not require an account and does not request access to contacts, location, camera, or microphone. Gameplay input is collected only through the game's own on-screen buttons.
If analytics, advertising, accounts, or third-party SDKs are added in a future version, review the privacy and Google Play Data safety requirements before release.
🚧 Project Status
Early testing / development.
The source code and automated debug-APK workflow are provided. The Android package must be built and tested on physical devices before wider distribution.
This debug APK is for testing. It is not a signed production release for Google Play.
🗺️ Planned Improvements
Difficulty levels
Sound effects and haptic feedback
Local high-score history
More game modes
Improved accessibility and responsive layouts
🤝 Contributions
Suggestions, bug reports, and improvements are welcome. Please open an issue or submit a pull request.
📄 License
Choose a license before accepting external contributions or distributing the project. For example, you may add an MIT License if you want others to reuse and modify the code under its terms.