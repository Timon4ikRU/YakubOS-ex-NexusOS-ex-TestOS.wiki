# Community Edition Guide

## 🚀 How to Create Your Own Version

### 1. Fork the Repository  
- Go to [YakubOS GitHub](https://github.com/Timon4ikRU/YakubOS-ex-NexusOS-ex-TestOS)  
- Click "Fork" to create your own copy  

### 2. Understand the Structure
```
YakubOS-ex-NexusOS-ex-TestOS/  
├── Python-version/  
│   ├── main.py          # Entry point  
│   ├── cmds.py          # All command handlers  
│   ├── bios.py          # BIOS system   
|   ├── cmd-list.py      # List of all commands for do_HELP
│   ├── bsod.py          # Error handling  
│   └── lang.py          # Localization system  
├── CSharp-version/   
│   └── Other files  
└── Documentation/  
```

### 3. Making Modifications

#### Add New Commands  
```python  
# In cmds.py  
def do_mycommand(self, arg):  
    """Description of my awesome command"""  
    print("Hello from community command!")  
```

#### Modify Existing Features  
```python  
# Edit any function in cmds.py, bios.py, etc.  
def do_help(self, arg):  
    # Your custom help implementation  
    print("Custom help system by [Your Name]")  
```

#### Change BIOS Settings  
```python  
# In bios.py - modify default settings  
self.settings = {  
    "sound": True,  
    "safe_mode": False,   
    "fast_boot": True,  
    "blocked_commands": []  
}  
```

### 4. Testing Your Changes  
```bash  
cd Python-version  
python main.py  
# Test all modified commands  
# Check BIOS functionality    
# Verify error handling  
```

### 5. Submission Guidelines

#### Naming Convention  
- **Community Version**: `NexusOS-X.X.X-cm`  
- **Release Candidate**: `NexusOS-X.X.X-cm_rc-X`  
- **Custom Codename**: `NexusOS-X.X.X-Siberian_Bear`  

#### Package Structure  
```
NexusOS-X.X.X-codename/  
├── NexusOS-X.X.X-codename-Windows/  
├── NexusOS-X.X.X-codename-Linux/  
└── CHANGELOG-community.md    # Describe your changes  
```

### 6. Submit Your Version  
1. Create .zip or .7z archive  
2. Email to: **timofey202419@outlook.com**  
3. Include:  
   - Your name/nickname  
   - List of changes  
   - Test results  
   - Preferred version name