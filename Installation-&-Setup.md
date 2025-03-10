# Installation & Setup

## 📥 Prerequisites
Before installing Quest_Master, ensure you have the following:

- **Python 3.8+** installed
- **pip** (Python package manager)
- A **Discord bot token**
- A **Google Cloud Service Account** with access to Google Sheets
- The necessary **Google API credentials**

---

## 🔽 1. Clone the Repository

```bash
git clone https://github.com/yourusername/Quest_Master.git
cd Quest_Master
```

---

## 📦 2. Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 🔑 3. Set Up Google API Service Account

1. Visit [[Google Cloud Console](https://console.cloud.google.com/)](https://console.cloud.google.com/).
2. Create a new project and enable the **Google Sheets API** and **Google Drive API**.
3. Navigate to **IAM & Admin > Service Accounts** and create a new service account.
4. Generate a **JSON key file** and save it in your project directory as `service_account.json`.
5. Share your **Google Sheets document** with the service account email (`example@yourproject.iam.gserviceaccount.com`) with **Editor** permissions.

---

## 📊 4. Google Spreadsheet Setup

Quest_Master relies on Google Sheets to track assignments. You need two main spreadsheets:

### **Finding Your [Google Spreadsheet](https://docs.google.com/spreadsheets/) and Data Sheet ID**

1. **Open Your [Google Spreadsheet](https://docs.google.com/spreadsheets/)**
   - Open the spreadsheet you want to use for Quest_Master.
   
2. **Get the Spreadsheet ID**
   - Look at the URL in your browser.
   - Example: `https://docs.google.com/spreadsheets/d/1CV44SsLShporYYjFS_esFALAfrKZ_Wpd-jyc6RCyZbo/edit`
   - The part between `/d/` and `/edit` is your **Spreadsheet ID**:
     - **`1CV44SsLShporYYjFS_esFALAfrKZ_Wpd-jyc6RCyZbo`**
   
3. **Get the Data Sheet ID**
   - Click on the specific sheet (tab) at the bottom of the spreadsheet.
   - Check the URL in your browser. It should now include `gid=`, followed by a number.
   - Example: `https://docs.google.com/spreadsheets/d/1CV44SsLShporYYjFS_esFALAfrKZ_Wpd-jyc6RCyZbo/edit?gid=88965702`
   - The number after `gid=` is your **Data Sheet ID**:
     - **`88965702`**

4. **Share Access with the Service Account**
   - Click **Share** in the top right of Google Sheets.
   - Add your service account email (from the JSON key file).
   - Set permission to **Editor**.

### **Before Assigning Tasks**
- Every user who will be assigned a task **must first enter their information** into the **Staff Sheet**.
- Ensure their Discord ID and relevant roles are added correctly in the **Staff Sheet** before using `/assign` or `/bulkassign`.

#### **Example Staff Document:**  
[[Google Spreadsheet Example](https://docs.google.com/spreadsheets/d/1fwX6xHKACtr-61pCsQUVVmDM3rjIkDPDLShFY9o5npY/edit?usp=sharing)](https://docs.google.com/spreadsheets/d/1fwX6xHKACtr-61pCsQUVVmDM3rjIkDPDLShFY9o5npY/edit?usp=sharing)

#### **Example Progress Document:**  
[[Google Spreadsheet Example](https://docs.google.com/spreadsheets/d/1CV44SsLShporYYjFS_esFALAfrKZ_Wpd-jyc6RCyZbo/edit?gid=88965702)](https://docs.google.com/spreadsheets/d/1CV44SsLShporYYjFS_esFALAfrKZ_Wpd-jyc6RCyZbo/edit?gid=88965702)

---

## 🛠 5. Configure Environment Variables

Create a `.env` file in the project root and add the following:

```
STAFF=YOUR_STAFF_DOCUMENT
DATA=YOUR_PROGRESS_DOCUMENT
ID=ID_OF_DATA_SHEET
TOKEN=YOUR_DISCORD_BOT_TOKEN
```

Replace `YOUR_STAFF_DOCUMENT` and `YOUR_PROGRESS_DOCUMENT` with the corresponding **Spreadsheet IDs**.
Replace `ID_OF_DATA_SHEET` with the **Data Sheet ID**.

---

## ⚙ 6. Configure Settings

Edit the `settings.toml` file to match your server setup:

```toml
[features]
check_old_entries = false

[channels]
assignment_log = # Channel for logging assignments
assignment_channel = # Staff assignment interaction
checkup_channel = # Sends checkup messages after X days
oneshot_channel = # Currently not used

[assignments]
hiatus = "Hungover" # Hiatus Role

[roles]
RP = ["B", "C"]
TL = ["D", "E"]
PR = ["F", "G"]
CLRD = ["H", "I"]
TS = ["J", "K"]
QC = ["L", "M"]
UPD = ["N", "O"]
```

---

## 🚀 7. Start the Bot

```bash
python bot_brewery.py
```

Once the bot is running, it will begin logging assignments and updating your Google Sheets automatically!

---
