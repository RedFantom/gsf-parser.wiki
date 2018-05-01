Screen Parsing is a process by means of which more data is collected by automatically taking screenshots and analyzing them for useful data. In order to do this, the GUI Profile of the character selected for realtime parsing is parsed. For more information, check the individual feature descriptions below.

Make sure to set your game mode to `Fullscreen (Windowed)` before attempting to use screen parsing.

## Tracking Penalty
To calculate the tracking penalty, the position of your cursor is tracked with respect to the middle of your primary monitor. If you have correctly set-up your ships in the build calculator, in addition to the tracking in degrees, the actual tracking penalty in percent points is calculated. If you have enabled the overlay for screen parsing, the percentage will be shown in realtime. The update rate depends on your computer performance.

## Ship health
This is a rather CPU-intensive feature. In order to determine the health level of your ship, the colors of the ship health indicator that is shown when in-game are determined, and with this information a health number is calculated. This is done in steps of 25%. More accurate results are not possible at this time, due to the limited amount of possible colors shown in the ship health indicator.

## Mouse and Keyboard
This feature logs your (GSF-related) keystrokes and mouse movements in order to be able to generate markers in the TimeLine widget (see the File Parsing section). This feature is the lightest of all screen parsing features, and enabled by default for the best experience.

## Spawn Timer
This feature is in bèta at the time of writing. The feature works in a very complicated and sometimes unstable manner, and does not always produce accurate results. The goal of the feature is to show a countdown timer that shows how much time is left until the next spawn.

## MiniMap Location
As described in the Realtime Parsing, enabling this feature makes it possible to share your location on the map with other players on your team through a specialized server.

## Map and Match Type
This feature uses feature matching to determine what map is shown in the MiniMap UI element. This data is currently not processed during file parsing, but only sent to the GSF Parser Discord Bot Server. This feature is pretty accurate, but if the UI element is hidden behind other UI elements, it may not produce accurate results. Use the GSF Discord Bot to retrieve the information gathered.

## Dynamic SWTOR Window Location Support
This feature uses platform-specific window-manager function calls to find the location of the SWTOR window when the game is not in `Fullscreen (Windowed)` mode. This feature is highly unstable.