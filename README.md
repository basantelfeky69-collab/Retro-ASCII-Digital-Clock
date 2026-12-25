# Assembly Digital Clock & Hourly Timer

A 24-hour digital clock and countdown timer built using **x86 Assembly (8086)** and **GUI Turbo Assembler**. The program tracks the current time, dynamically switches to a timer mode calculating the remaining time until the next hour, and features custom console colors and audio alerts.

##  Project Overview
This project demonstrates low-level programming concepts in Assembly, including system time handling, real-time countdown logic, text color attributes (BIOS/DOS interrupts), and sound generation (PC speaker beeps).

##  Key Features
* **24-Hour Digital Clock:** Displays the current time clearly in a 24-hour format with **pink** text styling.
* **Countdown Timer Mode:** Switches to a timer showing the exact time remaining until the next hour, styled in **yellow**.
* **Audio Alarm:** Plays an alert sound (3 consecutive beeps) when the countdown reaches zero (`00:00:00`).
* **Visual Notification:** Prints the message `"a new hour has reached"` once the hour turns.

##  Tools & Technologies
* **Language:** x86 Assembly (8086)
* **Assembler / IDE:** GUI Turbo Assembler (TASM)

##  How to Run
1. Open **GUI Turbo Assembler**.
2. Load the `.asm` source file from this repository.
3. Assemble, link, and run the program to view the clock and switch between modes.
