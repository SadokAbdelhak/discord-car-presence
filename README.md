## 🚗 Show Your Car on Discord (Custom Rich Presence)

Make your Discord profile say "Driving [your car]" with a picture of it, just like a game would.

No programming experience needed. If you can copy and paste, you can do this.

- Realistic time: 20-30 minutes the first time, mostly installing things and waiting for Discord to process your image.


---
### What you will get:

On your Discord profile, under your name:

- A title (example: Driving Geely Coolray)
- A second line of text (example: On the road)
- A picture of your car
- A running timer (example: 00:12:30)
---
### What you need:
- A computer (Windows, Mac or Linux)
- Python 3.9 or newer. You dont need to know it and step 1 show how to install it, and you can skip if ```python --version``` (inside cmd) already prints a version number.
- **pypresence**, step 5 installs it for you.
- The Discord desktop app.
- A square picture of your car (1024*1024).
--- 
### Limits:
- Your computer must be on, with Discord open and the script is running, if you close the script the activity will disappear.
- It cannot run from a phone.
- Discord allows the word "**Playing**" in front of the activity name.You can't change that word to driving.
---
#### Step 1: Install Python:
Go to https://www.python.org/downloads/ and click the big download button.
Open the installer.
Important (Windows): tick the box "Add Python to PATH" at the bottom of the first screen, then click Install Now.

**To check it worked, open a terminal:**
Windows: press the Windows key, type cmd, press Enter.
Mac: press Cmd + Space, type terminal, press Enter.

Then type this and press Enter:

python --version

You should see something like Python 3.12.1. On Mac or Linux you may need python3 --version instead. If so, use python3 instead of python for the rest of this guide.

---
#### Step 2: Create a Discord Application
1. Go to https://discord.com/developers/applications and log in.
2. Click skip then Create **New Application**
3. Type the name you want to appear on your profile, for example "Geely Coolray", and accept the terms.
4. On the General Information page, find Application ID and click Copy. and save it somewhere safe.
---
#### Step 3: Upload your car picture
- In General info you will see a box where you can put a picture (1024*1024, 10MB max, 1:1 Aspect Ratio).
---
#### Step 4: Get the script
1. Create a new folder on your computer, for exmaple ```discord-car```
2. Inside it, create a text file named presence.py. Make sure it ends in .py and not .txt. On Windows, enable View → File name extensions in File Explorer to check.
3. Open it with Notepad (or any text editor), paste the code below, and save.


```python
from pypresence import Presence
import time

# ==Edit These==
APPLICATION_ID = "PASTE_YOUR_APPLICATION_ID_HERE"
LINE_1 = "Driving Geely Coolray"   # first line of text
LINE_2 = "On the road"             # second line of text
# ====

rpc=Presence(APPLICATION_ID)
rpc.connect()

rpc.update(
details=LINE_1,
state=Line_2,
start=time.time(),
)
print("Activity is live! Press Ctrl+C to stop.")

while True:
  time.sleep(15)
```
Replace the values in the `EDIT THESE` section with your own. Keep the quotation marks `" "`.

---
#### Step 5: Install the helper and run
  1. Open a terminal inside your folder.
      - **Windows**: open the folder, click the adress bar, type `cmd`, press Enter.
      - **Mac**: right-click the folder and choose **New Termina at Folder**.
  2. Install the helper:(once only)

    ```pip install pypresence```

  3. Make sure the Discord desktop app is open, then run:

    ```python presence.py```

  4. Look at your Discord Activity

To stop it, press Ctrl+C in the terminal, or just close the terminal window.

---

#### How It looks :
<img width="282" height="153" alt="Screenshot 2026-12-14 012838" src="https://github.com/user-attachments/assets/7f590410-6703-47b7-90e5-b6032ddb3226" />
*In this picture I removed the first line (Driving Geely Coolray)
