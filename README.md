🟣 ColorBot For Valorant Purple Outline Detection (Educational)
📖 Overview
This is an open-source project built strictly for Educational and Research Purposes.

The primary goal of this repository is to explore and understand the following computer science and engineering concepts:

Computer Vision: Real-time pixel analysis and screen capturing using high-performance libraries.

Color Space & Object Detection: Identifying specific objects based on their distinct color signatures (specifically the Purple Outline in Colorblind Mode) within a complex, dynamic background.

Hardware-Level Input Emulation: Understanding how Windows processes keyboard and mouse inputs, and the architectural differences between User-mode APIs (SendInput) and Kernel-mode Drivers (Interception).

⚠️ IMPORTANT DISCLAIMER: This project is NOT intended for use in competitive multiplayer games. The author does not condone cheating and is not responsible for any account bans or violations of Terms of Service (ToS). Use this knowledge responsibly.

✨ Features
Real-time Screen Capture: Utilizes high-speed screen capturing to grab a specific region around the crosshair.

Vectorized Color Matching: Uses NumPy for matrix operations to efficiently filter pixels that match the specific Purple color range (RGB/HSV) without relying on slow Python for loops.

Kernel-Level Input Injection (Interception): Integrates the Interception Driver (via a custom C++ wrapper) to simulate hardware-level input. This demonstrates how to send inputs that bypass the Windows LLMHF_INJECTED flag.

Dynamic Configuration: Allows users to adjust the Field of View (FOV), Color Tolerance, and Trigger Delays in real-time to observe how the detection algorithm behaves.

🔑 License Activation (Required to Access)
This software is protected by a Hardware ID (HWID) licensing system. To use the application, you must generate a valid license key using the provided Keygen tool.

How to generate a key:
When you first launch the application, it will display your unique HWID on the screen.

Copy this HWID.

Open the Keygen (included in the release or source code) and paste your HWID into it.

The Keygen will generate a license key bound to your specific hardware.

Paste this generated key back into the application to unlock it.

Note: The license is bound to your hardware ID. If you change your motherboard or main network adapter, you will need to generate a new key.

⚙️ Architecture
Capture Module: Continuously captures a small region (e.g., 15x15 pixels) at the center of the screen.

Processing Module: Converts the captured image into a NumPy array. Uses bitwise operations to create a color mask for the Purple outline. It then counts the number of matching pixels.

Action Module: If the number of matching pixels exceeds a certain threshold, a click signal is sent via the Interception Driver, demonstrating Kernel-level hardware emulation.

🛠️ Installation & Build
(See build.bat and requirements.txt for detailed instructions)

Install Python 3.10+ and Visual Studio C++ (Desktop development with C++).

Install the Interception Driver (required for Kernel-level input emulation).

Install Python dependencies:

bash
pip install -r requirements.txt
Compile the C++ Wrapper (DLL):

bash
build_dll.bat
Run the application:

bash
python main.py
🎓 Educational Value (What you can learn)
How GetAsyncKeyState and Low-Level Keyboard Hooks work under the hood.

Optimizing pixel-scanning algorithms using NumPy (Vectorization vs. For-loops).

The mechanics of the Interception Driver and how it bypasses standard Windows API input checks.

How game engines render outlines in Colorblind Modes (e.g., Tritanopia) and how to mathematically isolate those colors.

⚖️ License
This project is distributed under the MIT License. You are free to use, modify, and distribute the code for educational and research purposes only.

Author: @andrewtuff
Disclaimer: This repository is for research into Computer Vision and Windows Kernel-level input emulation. It is not affiliated with, endorsed by, or intended for use in any specific video game.

*DO NOT USING FOR CHEATING LIKE VANGUARD BECAUSE VANGUARD CAN DESTROYED YOUR HWID AND BAN ( 4 MOTHS UNBAN )*

