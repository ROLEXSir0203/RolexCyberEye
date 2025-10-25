RolexCyberEye - Simple File Integrity Monitor (FIM)
This is a beginner-friendly cybersecurity project written in Python. It's a command-line tool that acts as a File Integrity Monitor (FIM) to detect unauthorized changes to your files.

This tool is cross-platform and will run on Windows, macOS, and any Linux distribution (like Kali, Parrot, etc.) as long as Python 3 is installed, as it uses only standard Python libraries.

What It Does 🛡️
A File Integrity Monitor is a crucial defensive security tool that helps you detect potential breaches, malware, or unauthorized tampering. It works by creating a cryptographic record of your files when they are in a "known good" state.

It operates in two main stages:

Create Baseline (Option 1):

The script scans the designated directory.

It calculates a unique SHA-256 hash (a "digital fingerprint") for every file.

It saves all these "known good" fingerprints into a file named baseline.txt.

Check Integrity (Option 2):

The script re-scans the directory and calculates new fingerprints.

It compares the new fingerprints against the saved ones in the baseline.

It reports any differences, providing a clear alert on any file that may have been compromised:

[MODIFIED]: A file's content has changed. (A critical alert!)

[NEW]: A new file has been added to the directory.

[DELETED]: A file from the baseline has been removed.

Detecting these changes early is essential for identifying the presence of malware, ransomware, or an intruder.

**
🛠️ How to Use and Setup
Follow these steps to clone the project, navigate to the script, and run the File Integrity Monitor:

Clone the Repository: Use git clone to download the project to your local machine:

Bash

git clone https://github.com/ROLEXSir0203/RolexCyberEye.git
Change Directory: Since the main script (RolexFIM.py) is nested inside a sub-folder, navigate into the directory that contains the script:

Bash

cd RolexCyberEye/RolexFIM
Run the Script: Execute the Python script using your terminal:

Bash

python RolexFIM.py
# If the above command doesn't work, try python3:
# python3 RolexFIM.py
**
