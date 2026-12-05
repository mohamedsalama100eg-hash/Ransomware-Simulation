# Ransomware-Simulation
=====================================================
README - Ransomware Simulation Lab
Student: Mohamed Emad Salama
Date   : August 2026
=====================================================

WHAT IS THIS PROJECT?
----------------------
This is an educational ransomware-like simulation
The purpose is to understand how ransomware behaves,
what artifacts it creates, and how SOC analysts
can detect and investigate it.

THIS IS NOT REAL MALWARE.
It only works on dummy files in TestFiles folder.
It cannot spread, steal data, or cause real damage.

=====================================================
PROJECT FILES:
--------------
encryptor.py         --> Main simulation program
secret.key           --> Encryption key (auto-generated)
behavior_mapping.txt --> Behavior analysis table
iocs.txt             --> Indicators of Compromise
detection_ideas.txt  --> Detection engineering ideas
report.txt           --> Full technical report
README.txt           --> This file
safety_statement.txt --> Safety declaration

TestFiles/           --> Dummy target files ONLY
Logs/                --> Program activity logs

=====================================================
HOW TO RUN (Inside isolated VM only):
--------------------------------------
Step 1: Open Command Prompt
Step 2: cd C:\Users\me288\Desktop\MalwareLab
Step 3: python encryptor.py
Step 4: Choose 1 to encrypt / 2 to decrypt / 3 to exit

KILL SWITCH:
------------
Create a file called KILLSWITCH.txt in MalwareLab
folder to stop the program immediately at any time.

=====================================================
SAFETY RULES FOLLOWED:
-----------------------
- Runs inside isolated VMware VM only
- Targets dummy files in TestFiles folder only
- No network activity or propagation
- No credential theft or keylogging
- No persistence on real systems
- No connection to internet or real network
- Full decryption/restoration available
- Kill switch implemented
=====================================================
