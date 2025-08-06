# Detective's Journal - Godot Project Structure

## Project Folder Structure
```
DetectivesJournal/
├── project.godot
├── export_presets.cfg
├── assets/
│   ├── images/
│   │   ├── ui/
│   │   │   ├── journal_background.png
│   │   │   ├── page_texture.png
│   │   │   └── button_styles/
│   │   ├── characters/
│   │   │   ├── riley_portrait.png
│   │   │   ├── alex_portrait.png
│   │   │   └── sam_portrait.png
│   │   └── locations/
│   │       ├── moonbeam_cafe.png
│   │       └── apartment_sketch.png
│   ├── audio/
│   │   ├── sfx/
│   │   │   ├── page_turn.ogg
│   │   │   ├── dice_roll.ogg
│   │   │   └── writing_sound.ogg
│   │   └── music/
│   │       ├── investigation_ambient.ogg
│   │       └── tension_theme.ogg
│   └── fonts/
│       ├── journal_handwriting.ttf
│       └── dialogue_text.ttf
├── scenes/
│   ├── Main.tscn
│   ├── ui/
│   │   ├── JournalUI.tscn
│   │   ├── ChoiceButton.tscn
│   │   ├── DiceRoll.tscn
│   │   └── CharacterProfile.tscn
│   ├── investigation/
│   │   ├── InvestigationScene.tscn
│   │   ├── CafeScene.tscn
│   │   └── ApartmentScene.tscn
│   └── menus/
│       ├── MainMenu.tscn
│       ├── CaseSelect.tscn
│       └── Settings.tscn
├── scripts/
│   ├── autoload/
│   │   ├── GameManager.gd
│   │   ├── CaseData.gd
│   │   └── SaveSystem.gd
│   ├── ui/
│   │   ├── JournalUI.gd
│   │   ├── ChoiceButton.gd
│   │   └── DiceRoll.gd
│   ├── investigation/
│   │   ├── InvestigationScene.gd
│   │   └── NPCDialogue.gd
│   └── data/
│       ├── Character.gd
│       ├── Case.gd
│       └── Clue.gd
├── data/
│   ├── cases/
│   │   ├── missing_influencer.json
│   │   ├── crypto_trader.json
│   │   └── remote_worker.json
│   ├── characters/
│   │   ├── player_character.json
│   │   └── npc_database.json
│   └── save_data/
│       └── (save files will be created here)
└── addons/
    └── (third-party plugins if needed)
```

## Core Data Structures

### Character Stats System
```gdscript
# scripts/data/Character.gd
class_name Character
extends Resource

@export var name: String
@export var observation: int = 0
@export var rhetoric: int = 0
@export var current_case: String = ""
@export var completed_cases: Array[String] = []
@export var total_experience: int = 0

func get_skill_modifier(skill_name: String) -> int:
    match skill_name.to_lower():
        "observation":
            return observation
        "rhetoric":
            return rhetoric
        _:
            return 0

func add_experience(amount: int):
    total_experience += amount
    # Could implement leveling up here later
```

### Case Data Structure
```gdscript
# scripts/data/Case.gd
class_name Case
extends Resource

@export var case_id: String
@export var title: String
@export var description: String
@export var initial_scene: String
@export var estimated_duration: int # in minutes
@export var required_level: int = 1
@export var investigation_phases: Array[InvestigationPhase] = []
@export var possible_conclusions: Array[CaseConclusion] = []

class InvestigationPhase:
    var phase_name: String
    var time_period: String
    var available_actions: Array[InvestigationAction] = []
    var phase_description: String

class InvestigationAction:
    var action_id: String
    var action_name: String
    var description: String
    var required_skill: String
    var difficulty: int
    var success_outcome: String
    var failure_outcome: String
    var prerequisites: Array[String] = []
    var makes_unavailable: Array[String] = []

class CaseConclusion:
    var conclusion_id: String
    var title: String
    var description: String
    var required_clues: Array[String] = []
    var outcome_text: String
```

### Clue System
```gdscript
# scripts/data/Clue.gd
class_name Clue
extends Resource

@export var clue_id: String
@export var name: String
@export var description: String
@export var source: String # where it was found
@export var importance: int # 1-3, affects UI display
@export var related_clues: Array[String] = []
@export var unlocks_actions: Array[String] = []
```

## Core Game Systems

### Game Manager (Autoload)
```gdscript
# scripts/autoload/GameManager.gd
extends Node

signal investigation_phase_changed(new_phase: String)
signal clue_discovered(clue: Clue)
signal action_completed(action_id: String, success: bool)

var player_character: Character
var current_case: Case
var discovered_clues: Array[Clue] = []
var current_phase: String = ""
var available_actions: Array[String] = []
var completed_actions: Array[String] = []

func _ready():
    # Initialize player character with default stats
    player_character = Character.new()
    player_character.name = "Detective"
    player_character.observation = 2
    player_character.rhetoric = 1

func start_case(case_id: String):
    current_case = load_case_data(case_id)
    discovered_clues.clear()
    completed_actions.clear()
    current_phase = current_case.investigation_phases[0].phase_name
    update_available_actions()
    investigation_phase_changed.emit(current_phase)

func load_case_data(case_id: String) -> Case:
    var file_path = "res://data/cases/" + case_id + ".json"
    # JSON loading logic would go here
    # For now, return a basic case structure
    var case = Case.new()
    case.case_id = case_id
    return case

func perform_action(action_id: String) -> bool:
    if action_id not in available_actions:
        return false
    
    completed_actions.append(action_id)
    update_available_actions()
    action_completed.emit(action_id, true) # success determined by dice roll
    return true

func discover_clue(clue: Clue):
    if clue not in discovered_clues:
        discovered_clues.append(clue)
        clue_discovered.emit(clue)
        update_available_actions()

func update_available_actions():
    # Logic to determine what actions are available based on:
    # - Current phase
    # - Completed actions
    # - Discovered clues
    # - Time constraints
    pass

func advance_phase():
    # Move to next investigation phase
    var current_phase_index = 0
    for i in range(current_case.investigation_phases.size()):
        if current_case.investigation_phases[i].phase_name == current_phase:
            current_phase_index = i
            break
    
    if current_phase_index < current_case.investigation_phases.size() - 1:
        current_phase = current_case.investigation_phases[current_phase_index + 1].phase_name
        update_available_actions()
        investigation_phase_changed.emit(current_phase)
```

### Dice Rolling System
```gdscript
# scripts/ui/DiceRoll.gd
class_name DiceRollSystem
extends Control

signal roll_completed(result: int, success: bool)

@onready var dice1_sprite = $DiceContainer/Dice1
@onready var dice2_sprite = $DiceContainer/Dice2
@onready var result_label = $ResultContainer/ResultLabel
@onready var roll_button = $RollButton

var target_difficulty: int = 10
var skill_modifier: int = 0
var is_rolling: bool = false

func setup_roll(difficulty: int, modifier: int, skill_name: String):
    target_difficulty = difficulty
    skill_modifier = modifier
    roll_button.text = "Roll " + skill_name + " (Need " + str(difficulty) + ")"
    roll_button.disabled = false
    result_label.text = ""

func _on_roll_button_pressed():
    if is_rolling:
        return
    
    is_rolling = true
    roll_button.disabled = true
    
    # Animate dice rolling
    animate_dice_roll()

func animate_dice_roll():
    # Simple animation - in real game you'd have actual dice sprites
    var tween = create_tween()
    
    # Simulate rolling animation
    for i in range(10):
        var temp_roll1 = randi_range(1, 6)
        var temp_roll2 = randi_range(1, 6)
        dice1_sprite.text = str(temp_roll1)
        dice2_sprite.text = str(temp_roll2)
        await get_tree().create_timer(0.1).timeout
    
    # Final result
    var final_roll1 = randi_range(1, 6)
    var final_roll2 = randi_range(1, 6)
    var total = final_roll1 + final_roll2 + skill_modifier
    var success = total >= target_difficulty
    
    dice1_sprite.text = str(final_roll1)
    dice2_sprite.text = str(final_roll2)
    
    var modifier_text = ""
    if skill_modifier > 0:
        modifier_text = " + " + str(skill_modifier)
    
    result_label.text = str(final_roll1) + " + " + str(final_roll2) + modifier_text + " = " + str(total)
    
    if success:
        result_label.modulate = Color.GREEN
        result_label.text += " (Success!)"
    else:
        result_label.modulate = Color.RED
        result_label.text += " (Failed)"
    
    is_rolling = false
    roll_completed.emit(total, success)
```

### Save System
```gdscript
# scripts/autoload/SaveSystem.gd
extends Node

const SAVE_FILE = "user://detective_save.dat"

func save_game():
    var save_dict = {
        "player_character": serialize_character(GameManager.player_character),
        "current_case": GameManager.current_case.case_id if GameManager.current_case else "",
        "discovered_clues": serialize_clues(GameManager.discovered_clues),
        "completed_actions": GameManager.completed_actions,
        "current_phase": GameManager.current_phase,
        "version": "1.0"
    }
    
    var save_file = FileAccess.open(SAVE_FILE, FileAccess.WRITE)
    save_file.store_string(JSON.stringify(save_dict))
    save_file.close()

func load_game() -> bool:
    if not FileAccess.file_exists(SAVE_FILE):
        return false
    
    var save_file = FileAccess.open(SAVE_FILE, FileAccess.READ)
    var json_string = save_file.get_as_text()
    save_file.close()
    
    var json = JSON.new()
    var parse_result = json.parse(json_string)
    
    if parse_result != OK:
        return false
    
    var save_data = json.data
    
    # Restore game state
    GameManager.player_character = deserialize_character(save_data.player_character)
    GameManager.completed_actions = save_data.completed_actions
    GameManager.current_phase = save_data.current_phase
    
    if save_data.current_case != "":
        GameManager.start_case(save_data.current_case)
    
    return true

func serialize_character(character: Character) -> Dictionary:
    return {
        "name": character.name,
        "observation": character.observation,
        "rhetoric": character.rhetoric,
        "completed_cases": character.completed_cases,
        "total_experience": character.total_experience
    }

func deserialize_character(data: Dictionary) -> Character:
    var character = Character.new()
    character.name = data.name
    character.observation = data.observation
    character.rhetoric = data.rhetoric
    character.completed_cases = data.completed_cases
    character.total_experience = data.total_experience
    return character

func serialize_clues(clues: Array[Clue]) -> Array:
    var serialized = []
    for clue in clues:
        serialized.append({
            "clue_id": clue.clue_id,
            "name": clue.name,
            "description": clue.description,
            "source": clue.source
        })
    return serialized
```

## JSON Data Structure Examples

### Missing Influencer Case Data
```json
{
    "case_id": "missing_influencer",
    "title": "The Missing Influencer",
    "description": "Riley Chen, a lifestyle influencer with 52K followers, has disappeared after posting about visiting a café they never actually went to.",
    "initial_scene": "case_introduction",
    "estimated_duration": 60,
    "required_level": 1,
    "investigation_phases": [
        {
            "phase_name": "afternoon_investigation",
            "time_period": "4:30 PM - 6:00 PM",
            "phase_description": "Initial investigation window with time-sensitive opportunities",
            "available_actions": [
                {
                    "action_id": "visit_cafe",
                    "action_name": "Visit Moonbeam Café",
                    "description": "Interview the café staff before they close",
                    "required_skill": "rhetoric",
                    "difficulty": 12,
                    "time_limit": "5:00 PM",
                    "success_outcome": "detailed_cafe_info",
                    "failure_outcome": "basic_cafe_info"
                },
                {
                    "action_id": "analyze_social_media",
                    "action_name": "Analyze Social Media",
                    "description": "Deep dive into Riley's online presence while followers are active",
                    "required_skill": "observation",
                    "difficulty": 11,
                    "time_limit": "5:30 PM",
                    "success_outcome": "social_media_patterns",
                    "failure_outcome": "basic_social_info"
                },
                {
                    "action_id": "interview_alex",
                    "action_name": "Interview Alex Chen",
                    "description": "Talk to Riley's sibling before they leave for the airport",
                    "required_skill": "none",
                    "difficulty": 0,
                    "time_limit": "7:00 PM",
                    "success_outcome": "alex_background_info",
                    "failure_outcome": "alex_background_info"
                }
            ]
        }
    ],
    "clues": {
        "detailed_cafe_info": {
            "clue_id": "detailed_cafe_info",
            "name": "Café Staff Interview",
            "description": "Riley definitely wasn't at the café Monday. Security camera was broken. Riley seemed stressed about a deal falling through.",
            "importance": 3,
            "unlocks_actions": ["research_marcus_webb"]
        }
    }
}
```

This structure gives you:
1. **Modular design** - easy to add new cases without changing core code
2. **Data-driven content** - writers can create cases in JSON without coding
3. **Scalable save system** - handles complex game states
4. **Flexible investigation system** - supports various action types and constraints
5. **Clear separation of concerns** - UI, logic, and data are separate

Want me to continue with specific scene setups or UI implementations for any particular part?