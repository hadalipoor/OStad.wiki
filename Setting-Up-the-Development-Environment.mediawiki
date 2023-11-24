== Setting Up the Development Environment ==

This section guides you through setting up your development environment for working with the OStad ESP32 Arduino library. 

=== Step 1: Installing Visual Studio Code ===
# Download and install [https://code.visualstudio.com/ Visual Studio Code (VS Code)] for your operating system.
# After installation, open VS Code to begin configuration for Arduino development.

=== Step 2: Configuring VS Code for Arduino ===
# In VS Code, go to the Extensions view by clicking on the Extensions icon in the Activity Bar on the side of the window.
# Search for the "Arduino for Visual Studio Code" extension and install it. This extension provides an integrated development experience for Arduino development.

=== Step 3: Installing ESP32 Board Configuration ===
# Open the Arduino IDE, and go to File > Preferences.
# Enter the following URL in the "Additional Board Manager URLs" field: `https://dl.espressif.com/dl/package_esp32_index.json`
# Go to Tools > Board > Boards Manager, search for "ESP32", and install the latest version of the ESP32 platform.

=== Step 4: Installing Required Libraries ===
# Refer to the [https://github.com/hadalipoor/OStad/wiki/Prerequisites-and-Installation-Guide#user-content-Software_Dependencies OStad Wiki Software Dependencies] section.
# For each listed library, use the Library Manager in the Arduino IDE to search and install the required libraries. 

=== Step 5: Compiling and Uploading Code ===
# Open your OStad project in VS Code.
# Make sure the ESP32 board is selected under the Arduino Board Configuration.
# Compile the code by clicking the checkmark icon in the top-right corner.
# Connect your ESP32 to your computer via USB.
# Upload the code to your ESP32 by clicking the right arrow icon next to the checkmark.

== Conclusion ==
Following these steps will set up your development environment for working with the OStad ESP32 Arduino library. This setup allows you to develop, compile, and upload your projects efficiently.

