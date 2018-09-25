These are instructions to try out LG SVL Automotive Simulator without connecting it to any of self-driving car software stack.

1. Download [Windows](https://media.githubusercontent.com/media/lgsvl/simulator/binaries/auto-simulator-win64-474.zip) or [Linux](https://media.githubusercontent.com/media/lgsvl/simulator/binaries/auto-simulator-linux64-474.zip) builds as zip file. Each zip file is pretty large - around 1.1GB. Currently only 64-bit Windows 10 and 64-bit Ubuntu 16.04 is supported. It is recommended to have Nvidia 1080 or similar GPU to get good performance.

2. Unzip the archive and launch `simulator` executable.

3. Select desired window resolution and press `Play!` button.

4. Choose `Free Roaming` option in main menu. Other options are currently unavailable.

5. Select desired map. Use `SanFrancisco` if you want to drive around the car. Or use any other for trying out Duckiebots.

6. Press `+` sign on right to add new robot/car. Leave IP address unchanged, and choose appropriate robot - select `XE_Rigged-apollo` for SanFrancisco map or select `duckiebot-duckietown-ros` for other maps.

7. Press `Shift` and click `RUN`, the simulator will load map & desired vehicle.

8. Drive around with arrow keys and have fun! Most of options on left side work only for vehicle on SanFrancisco map, not on duckiebot.

Other fun things to try when using vehicle:

* check `Color Segment Camera` option to see automatic image segmentation. Press `D` to toggle to depth camera
* check `Enable Traffic` option to enable other vehicles on the map
* press `V` to change main camera view
* for Duckiebot vehicle press `TAB` to switch to map overview and use right mouse button to move it around.


