# Creating Custom Commands

## Basic Template  
```python  
def do_mycommand(self, arg):  
    """Description shown in HELP"""  
    print(f"Hello {arg}!" if arg else "Hello World!")  
```

## Add to Command System  
```python  
# In cmd_list.py, add to commands dictionary:  
commands = {  
    "mycommand": do_mycommand,  
}  
```

## Example Commands

### Echo Command  
```python  
def do_echo(self, arg):  
    """Repeat input text"""  
    print(arg if arg else "Usage: ECHO <text>")  

# In cmd_list.py:  
commands["echo"] = do_echo  
```

### File Counter    
```python  
def do_count(self, arg):  
    """Count files in directory"""  
    real_path = os.path.join("NexusOS_data", "C", self.current_dir[3:])  
    if os.path.exists(real_path):  
        files = [f for f in os.listdir(real_path) if os.path.isfile(os.path.join(real_path, f))]  
        dirs = [d for d in os.listdir(real_path) if os.path.isdir(os.path.join(real_path, d))]  
        print(f"Files: {len(files)}, Directories: {len(dirs)}")  
    else:  
        print("Directory not found")  

# In cmd_list.py:  
commands["count"] = do_count  
```

### Calculator with Memory  
```python  
memory = 0  

def do_mcalc(self, arg):  
    """Calculator with memory storage"""  
    global memory  
    if arg == "clear":  
        memory = 0  
        print("Memory cleared")  
    elif arg:  
        try:  
            result = eval(arg)  
            memory = result  
            print(f"Result: {result} (saved to memory)")  
        except:  
            print("Calculation error")  
    else:  
        print(f"Memory: {memory}")  

# In cmd_list.py:  
commands["mcalc"] = do_mcalc  
```

## Testing  
1. Add function to cmds.py  
2. Add to commands dictionary в cmd_list.py  
3. Run and test:  
```  
python main.py  
mycommand test  
help  
```