# Detective's Journal - Quick Project Setup Guide

## Step 1: Create New Godot Project (5 minutes)

1. Open Godot Engine
2. Click "New Project"
3. Project Name: `DetectivesJournal`
4. Choose your project folder location
5. Renderer: **Mobile** (optimized for your target platform)
6. Click "Create & Edit"

## Step 2: Create Folder Structure (5 minutes)

In the Godot FileSystem dock, right-click and create these folders:

```
assets/
├── images/
│   ├── ui/
│   ├── characters/
│   └── locations/
├── audio/
│   ├── sfx/
│   └── music/
└── fonts/

scenes/
├── ui/
├── investigation/
└── menus/

scripts/
├── autoload/
├── ui/
├── investigation/
└── data/

data/
├── cases/
├── characters/
└── save_data/
```

**Quick tip:** Create folders by right-clicking in FileSystem dock → "New Folder"

## Step 3: Set Up Autoload Scripts (10 minutes)

### Create GameManager.gd
1. Right-click `scripts/autoload/` → "New Script"
2. Path: `scripts/autoload/GameManager.gd`
3. Paste this code:

```gdscript
# scripts/autoload/GameManager.gd
extends Node

signal investigation_phase_changed(new_phase: String)
signal clue_discovered(clue_id: String)
signal action_completed(action_id: String, success: bool)

# Player stats
var player_observation: int = 2
var player_rhetoric: int = 1

# Current game state
var current_case_id: String = ""
var current_phase: String = ""
var discovered_clues: Array[String] = []
var completed_actions: Array[String] = []
var available_actions: Array[String] = []

func _ready():
    print("GameManager loaded successfully!")

func start_case(case_id: String):
    current_case_id = case_id
    discovered_clues.clear()
    completed_actions.clear()
    current_phase = "afternoon_investigation"
    update_available_actions()
    print("Started case: ", case_id)

func perform_action(action_id: String) -> bool:
    if action_id in available_actions:
        completed_actions.append(action_id)
        available_actions.erase(action_id)
        action_completed.emit(action_id, true)
        print("Completed action: ", action_id)
        return true
    return false

func discover_clue(clue_id: String):
    if clue_id not in discovered_clues:
        discovered_clues.append(clue_id)
        clue_discovered.emit(clue_id)
        print("Discovered clue: ", clue_id)

func update_available_actions():
    # For now, just add some test actions
    available_actions = ["visit_cafe", "analyze_social_media", "interview_alex"]
    # Remove completed actions
    for action in completed_actions:
        available_actions.erase(action)

func get_skill_modifier(skill: String) -> int:
    match skill.to_lower():
        "observation":
            return player_observation
        "rhetoric":
            return player_rhetoric
        _:
            return 0
```

### Create SaveSystem.gd
1. Right-click `scripts/autoload/` → "New Script"  
2. Path: `scripts/autoload/SaveSystem.gd`
3. Paste this code:

```gdscript
# scripts/autoload/SaveSystem.gd
extends Node

const SAVE_FILE = "user://detective_save.dat"

func save_game():
    var save_dict = {
        "player_observation": GameManager.player_observation,
        "player_rhetoric": GameManager.player_rhetoric,
        "current_case_id": GameManager.current_case_id,
        "current_phase": GameManager.current_phase,
        "discovered_clues": GameManager.discovered_clues,
        "completed_actions": GameManager.completed_actions,
        "version": "1.0"
    }
    
    var save_file = FileAccess.open(SAVE_FILE, FileAccess.WRITE)
    if save_file:
        save_file.store_string(JSON.stringify(save_dict))
        save_file.close()
        print("Game saved successfully!")
        return true
    else:
        print("Failed to save game!")
        return false

func load_game() -> bool:
    if not FileAccess.file_exists(SAVE_FILE):
        print("No save file found")
        return false
    
    var save_file = FileAccess.open(SAVE_FILE, FileAccess.READ)
    if not save_file:
        print("Failed to open save file")
        return false
    
    var json_string = save_file.get_as_text()
    save_file.close()
    
    var json = JSON.new()
    var parse_result = json.parse(json_string)
    
    if parse_result != OK:
        print("Failed to parse save file")
        return false
    
    var save_data = json.data
    
    # Restore game state
    GameManager.player_observation = save_data.get("player_observation", 2)
    GameManager.player_rhetoric = save_data.get("player_rhetoric", 1)
    GameManager.current_case_id = save_data.get("current_case_id", "")
    GameManager.current_phase = save_data.get("current_phase", "")
    GameManager.discovered_clues = save_data.get("discovered_clues", [])
    GameManager.completed_actions = save_data.get("completed_actions", [])
    
    print("Game loaded successfully!")
    return true

func _ready():
    print("SaveSystem loaded successfully!")
```

## Step 4: Register Autoloads (3 minutes)

1. Go to **Project → Project Settings**
2. Click **Autoload** tab
3. Add these autoloads:

| Path | Name | Enabled |
|------|------|---------|
| `res://scripts/autoload/GameManager.gd` | GameManager | ✓ |
| `res://scripts/autoload/SaveSystem.gd` | SaveSystem | ✓ |

4. Click "Add" for each one
5. Close Project Settings

## Step 5: Create Test Scene (7 minutes)

### Create Main.tscn
1. Scene dock → "+" → "2D Scene"
2. Rename "Node2D" to "Main"
3. Save as `scenes/Main.tscn`
4. Right-click Main node → "Attach Script"
5. Save as `scripts/Main.gd`
6. Paste this code:

```gdscript
# scripts/Main.gd
extends Node2D

func _ready():
    print("=== Detective's Journal - Test Scene ===")
    print("Player Stats:")
    print("  Observation: +", GameManager.player_observation)
    print("  Rhetoric: +", GameManager.player_rhetoric)
    
    # Test starting a case
    GameManager.start_case("missing_influencer")
    
    # Test discovering a clue
    GameManager.discover_clue("cafe_discrepancy")
    
    # Test performing an action
    GameManager.perform_action("visit_cafe")
    
    print("Available actions: ", GameManager.available_actions)
    print("Completed actions: ", GameManager.completed_actions)
    print("Discovered clues: ", GameManager.discovered_clues)

func _input(event):
    if event.is_action_pressed("ui_accept"):  # Space or Enter
        print("Testing save system...")
        SaveSystem.save_game()
    
    if event.is_action_pressed("ui_cancel"):  # Escape
        print("Testing load system...")
        SaveSystem.load_game()
```

### Add UI Label for feedback
1. Right-click Main node → "Add Child" → "Label"
2. In Inspector, set Label text to: "Detective's Journal Test\nPress SPACE to save, ESC to load\nCheck console for output"
3. Position the label where you can see it

## Step 6: Set Main Scene and Test (5 minutes)

1. **Project → Project Settings → Application → Run → Main Scene**
2. Set to `res://scenes/Main.tscn`
3. Close Project Settings
4. Press **F5** (or click Play button)
5. Choose `Main.tscn` as main scene when prompted
6. Click "Select Current"

**Expected Output in Console:**
```
GameManager loaded successfully!
SaveSystem loaded successfully!
=== Detective's Journal - Test Scene ===
Player Stats:
  Observation: +2
  Rhetoric: +1
Started case: missing_influencer
Discovered clue: cafe_discrepancy
Completed action: visit_cafe
Available actions: [analyze_social_media, interview_alex]
Completed actions: [visit_cafe]
Discovered clues: [cafe_discrepancy]
```

## Step 7: Test Save/Load (2 minutes)

1. With the test scene running, press **SPACE** - should see "Game saved successfully!"
2. Press **ESC** - should see "Game loaded successfully!"
3. Close the game

## Verification Checklist

✅ Project opens without errors  
✅ Console shows autoload success messages  
✅ Test scene runs and displays expected output  
✅ Save/load system works without errors  
✅ Folder structure is in place  

## What You Now Have

- **Working project structure** with proper organization
- **Core systems** (GameManager, SaveSystem) ready for expansion  
- **Test environment** to verify new features work
- **Foundation** for adding dice rolling, UI, and case data

## Next Steps

Now you're ready to add:
1. **Dice Rolling System** - the core gameplay mechanic
2. **Basic UI** - journal interface and choice buttons  
3. **Case Data Loading** - JSON-based case content
4. **Investigation Scenes** - interactive story elements

**Total Setup Time: ~20 minutes**

Your project is now ready for development! 🎉