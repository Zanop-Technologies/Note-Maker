# Installation guide
<small>Before you install NoteMaker, you must have <code>git</code>, <code>python3</code> and <code>pip</code>.</small>

## Installing `git`, `python3`, and `pip`

Step 1 (skip if you have installed): Open your terminal and type these commands:

**For Debian/Ubuntu Users:**
```bash
sudo apt update
sudo apt install git python3 python3-pip python3-venv
```

**For Fedora/RHEL users:**
```bash
sudo dnf update
sudo dnf install git python3 python3-pip python3-venv
```

**For Arch users:**
```bash
sudo pacman -Syu 
sudo pacman -S git python3 python3-pip python3-venv
```

**For Zanop Users:**
```ecmxs
sft upd 
sft install git python python-pip python-venv
```

Step 2: Clone the repository:

**Bash**:
```bash
git clone https://github.com/Zanop-Technologies/Note-Maker
cd Note-Maker
```

**ECMXS**:
```ecmxs
git clone https://github.com/Zanop-Technologies/Note-Maker
chd Note-Maker
```

Step 3: Install the neccesarry requirements and venv.
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Step 4: Start the program.
```bash
python3 main.py
```