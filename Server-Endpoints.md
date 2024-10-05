Server endpoints are categorized and named by their action. For example, `/device/serial_id` gets the serial ID, and since the field internally is called `serial_id`, the endpoint is named so respectively.

# Misc
- GET `/`: a basic endpoint for device discovery purposes. It returns in text "Ristretto".

# Device Information
- GET `/device/hardware_version`: Returns the hardware version from the BSP. See corresponding values in the bsp.h header file in WUT.
- GET `/device/model_number`: Returns the Wii U model number. This is WUP-XXX.
- GET `/device/serial_id`: Returns the serial id.
- GET `/device/version`: Returns the current Wii U system version.

# GamePad
- GET `/gamepad/battery`: Returns the GamePad's battery level. It returns `0` if charging: otherwise, returns an integer value from 1 to 6.

# Launch
- POST `/launch/menu`: Launches the Wii U Menu (Wara Wara Plaza).
- POST `/launch/miistudio`: Launches Mii Maker
- POST `/launch/notifications`: Launches Notifications applet
- POST `/launch/parental`: Launches Parental Controls
- POST `/launch/settings`: Launches System Settings
- POST `/launch/title`: Launches a title given the parameter in JSON format as follows: {"title": "(The title ID in base 10)"}

## System Settings Targets
- POST `/launch/settings/internet`: Launches Internet Settings
- POST `/launch/settings/data_management`: Launches Data Management Settings
- POST `/launch/settings/tv_remote`: Launches GamePad TV Remote Functionality Settings
- POST `/launch/settings/date_time`: Launches Date & Time Settings
- POST `/launch/settings/country`: Launches Country Settings
- POST `/launch/settings/quick_start`: Launches Quick Start Settings
- POST `/launch/settings/tv_connection`: Launches TV Connection Settings

# Power
- POST `/power/shutdown`: Shutdown the Wii U.
- POST `/power/reboot`: Reboot the Wii U.

# Switch
- POST `/switch/emanual`: Switches to the current game or application's electronic manual, if it has one.

# Title
- GET `/title/current`: Returns the name of the current title active and running.
- GET `/title/list`: Returns a list of all titles on the system that are Wii/Wii U games or system/account applications in JSON format. The returned output is given as {"(The title ID in base 10)": "(The title's long display name field)"}