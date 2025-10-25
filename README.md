# RolexCyberEye - Simple File Integrity Monitor (FIM)

This is a beginner-friendly cybersecurity project written in Python. It's a command-line tool that acts as a File Integrity Monitor (FIM) to detect unauthorized changes to your files.

This tool is cross-platform and will run on Windows, macOS, and any Linux distribution (like Kali, Parrot, etc.) as long as Python 3 is installed.

---

### What It Does

A File Integrity Monitor is a defensive security tool that helps you detect a potential security breach. It works in two stages:

1.  **Create Baseline (Option 1):** The script first scans a directory, calculating a unique SHA-256 hash (a "digital fingerprint") for every file. It saves all these "known good" fingerprints into a file named `baseline.txt`.
2.  **Check Integrity (Option 2):** You can run this option later to re-scan the directory. The script compares the *new* fingerprints against the *saved* ones in the baseline and reports any differences:
    * `[MODIFIED]`: A file's content has changed.
    * `[NEW]`: A new file has been added to the directory.
    * `[DELETED]`: A file from the baseline has been deleted.

Detecting these changes early is critical for identifying malware, ransomware, or an intruder.

---

### How to Use

1.  **Clone or Download:**
    Get the `fim.py` file onto your computer.

2.  **Open Your Terminal:**
    Navigate to the directory where you saved the script:
    ```bash
    cd /path/to/your/folder
    ```

3.  **Run the Script:**
    ```bash
    python fim.py
    ```
    (You may need to use `python3 fim.py` on some systems)

4.  **Step 1: Create a Baseline**
    * Choose option `1` from the menu.
    * This will create the `baseline.txt` file, capturing the "known good" state of your files.

5.  **Step 2: Check for Changes**
    * After some time (or after you intentionally modify, create, or delete a file for testing), run the script again.
    * Choose option `2` from the menu.
    * The script will scan the folder and print a report showing you exactly what has changed.

---

### Full Python Code (`fim.py`)

<details>
<summary>Click to expand the full Python code</summary>

```python
import os
import hashlib
import time

# The file to store the baseline hashes
BASELINE_FILE = "baseline.txt"

def calculate_hash(filepath):
    """Calculates the SHA-256 hash of a file."""
    sha256_hash = hashlib.sha256()
    try:
        with open(filepath, "rb") as f:
            # Read the file in chunks to handle large files
            for byte_block in iter(lambda: f.read(4096), b""):
                sha256_hash.update(byte_block)
            return sha256_hash.hexdigest()
    except IOError as e:
        print(f"  [!] Error reading {filepath}: {e}")
        return None

def create_baseline(directory_to_scan):
    """Scans a directory and saves file hashes to the baseline file."""
    print(f"\n[+] Creating baseline for: {directory_to_scan}")
    baseline = {}
    
    # os.walk recursively scans the directory
    for root, dirs, files in os.walk(directory_to_scan):
        for filename in files:
            filepath = os.path.join(root, filename)
            
            # Skip the baseline file itself!
            if filepath == os.path.join(os.getcwd(), BASELINE_FILE):
                continue

            file_hash = calculate_hash(filepath)
            if file_hash:
                # Use os.path.relpath to store relative paths
                # This makes the baseline more portable
                relative_path = os.path.relpath(filepath, os.getcwd())
                baseline[relative_path] = file_hash
                print(f"  ... Hashing: {relative_path}")

    try:
        with open(BASELINE_FILE, "w") as f:
            for filepath, file_hash in baseline.items():
                f.write(f"{filepath}::{file_hash}\n")
        print(f"\n[+] Baseline created successfully: {BASELINE_FILE}")
    except IOError as e:
        print(f"\n[!] Error writing baseline file: {e}")

def check_integrity(directory_to_scan):
    """Checks the directory's integrity against the saved baseline."""
    print(f"\n[+] Checking integrity for: {directory_to_scan}")
    
    # 1. Load the baseline
    saved_baseline = {}
    try:
        with open(BASELINE_FILE, "r") as f:
            for line in f:
                if '::' in line:
                    filepath, file_hash = line.strip().split("::", 1)
                    saved_baseline[filepath] = file_hash
    except FileNotFoundError:
        print(f"\n[!] Baseline file '{BASELINE_FILE}' not found.")
        print("    Please create a baseline first (Option 1).")
        return
    except IOError as e:
        print(f"\n[!] Error reading baseline file: {e}")
        return

    if not saved_baseline:
        print("\n[!] Baseline file is empty. Please create a baseline first.")
        return

    # 2. Scan the current directory
    current_files = {}
    for root, dirs, files in os.walk(directory_to_scan):
        for filename in files:
            filepath = os.path.join(root, filename)

            # Skip the baseline file itself!
            if filepath == os.path.join(os.getcwd(), BASELINE_FILE):
                continue
                
            file_hash = calculate_hash(filepath)
            if file_hash:
                relative_path = os.path.relpath(filepath, os.getcwd())
                current_files[relative_path] = file_hash

    # 3. Compare current scan with the baseline
    print("\n--- Integrity Check Report ---")
    start_time = time.ctime()
    print(f"Report Time: {start_time}\n")

    all_files = set(saved_baseline.keys()) | set(current_files.keys())
    has_changes = False

    for filepath in sorted(all_files):
        if filepath not in current_files:
            print(f"[DELETED]  {filepath}")
            has_changes = True
        elif filepath not in saved_baseline:
            print(f"[NEW]      {filepath}")
            has_changes = True
        elif saved_baseline[filepath] != current_files[filepath]:
            print(f"[MODIFIED] {filepath}")
            has_changes = True

    if not has_changes:
        print(">>> No changes detected. All files are in a known good state. <<<")
    
    print("\n--- End of Report ---")


def main_menu():
    """Displays the main menu and gets user input."""
    print("\n" + "="*30)
    print("   Simple File Integrity Monitor")
    print("="*30)
    print("1. Create a new baseline")
    print("2. Check integrity against baseline")
    print("3. Exit")
    
    while True:
        choice = input("Enter your choice (1-3): ")
        if choice in ['1', '2', '3']:
            return choice
        else:
            print("[!] Invalid choice. Please enter 1, 2, or 3.")

if __name__ == "__main__":
    # Get the directory where the script is located
    # We will scan this directory by default
    script_directory = os.getcwd() 

    while True:
        choice = main_menu()
        
        if choice == '1':
            print(f"\nThis will scan the current directory: {script_directory}")
            confirm = input("Are you sure? (y/n): ").lower()
            if confirm == 'y':
                create_baseline(script_directory)
            else:
                print("Baseline creation cancelled.")
        
        elif choice == '2':
            check_integrity(script_directory)
        
        elif choice == '3':
            print("Exiting.")
            break
