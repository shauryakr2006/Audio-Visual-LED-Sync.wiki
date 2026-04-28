## 📦 Installation

### Option 1: Download & Run (.exe) — **Easiest for Non-Programmers**

1. Go to [**Releases**](../../releases)
2. Download `Audio-Visual-LED-Sync.exe` (latest version)
3. Double-click to launch — no installation needed, no dependencies required
4. Pair your LED strip via Windows Bluetooth settings first

### Option 2: Install from Source (Python)

**Requirements:**
- Python 3.10 or higher
- pip (Python package manager)

**Steps:**

```bash
# Clone the repository
git clone https://github.com/yourusername/Audio-Visual-LED-Sync.git
cd Audio-Visual-LED-Sync

# Create virtual environment (optional but recommended)
python -m venv venv
venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Run the app
python main.pyw
```

---

## 🚀 Quick Start

### 1. Pair Your LED Strip

1. Open **Windows Settings** → **Bluetooth & devices** → **Devices**
2. Power on your LED strip
3. Click **Add device** → **Bluetooth**
4. Select your strip from the list (e.g., "Gesto LED", "ELK-BLEDOM")
5. Wait for pairing confirmation

### 2. Launch the App

- **From .exe:** Double-click `Audio-Visual-LED-Sync.exe`
- **From source:** `python main.pyw`

### 3. Start Syncing!

- Select a mode from the sidebar (Screen Sync, Music Sync, Breathing, etc.)
- Adjust **Brightness**, **Speed**, and **Colour** using footer sliders
- Open **⚙ Settings** for advanced tuning

---