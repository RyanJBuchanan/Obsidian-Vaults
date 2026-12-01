# Dynamic Dialogue & Quest Flag System Guide

This guide explains how to dynamically update an interactable object's text based on game events, quest completion, items collected, or general story progress flags.

---

## Step 1: Define Global Game Flags

In your main game manager object (e.g., `obj_game`'s **Create Event** or global initialization script), initialize a struct to hold all the quest and story state variables. Using a struct is clean and keeps all flags organized.

```gml
// Initialize a global struct to hold story flags
global.story_flags = {
    talked_to_king: false,
    boss_defeated: false,
    has_key: false,
    villager_quest_stage: 0 // 0 = Not started, 1 = Active, 2 = Completed
};
```

---

## Step 2: Implement Dynamic Dialogue in `obj_interactable`

Instead of the player directly copying a static `text` array variable, we should let `obj_interactable` decide what text to deliver using a method (function) or conditional logic.

### Option A: Conditional Methods (Recommended for complex NPCs)
In `obj_interactable`'s **Create Event**, define a custom function `get_dialogue` that returns the correct text array depending on global flags:

```gml
// Default fallback dialogue
text = ["This is the default text."];

// Define a dynamic getter function
get_dialogue = function() {
    // Stage 0: Villager hasn't given the quest yet
    if (global.story_flags.villager_quest_stage == 0) {
        return [
            "Hello stranger!",
            "Could you please find my lost Cola bottle? It's somewhere nearby."
        ];
    }
    
    // Stage 1: Quest is active, but player doesn't have the item yet
    if (global.story_flags.villager_quest_stage == 1 && !global.story_flags.has_key) {
        return [
            "Please hurry, I need that bottle!",
            "I saw a crab holding it earlier..."
        ];
    }
    
    // Stage 2: Player has the item, ready to turn in
    if (global.story_flags.villager_quest_stage == 1 && global.story_flags.has_key) {
        // Update the quest flag state
        global.story_flags.villager_quest_stage = 2;
        
        return [
            "Oh, you found my bottle! Thank you so much!",
            "Take these 10 Gold coins as a reward."
        ];
    }
    
    // Stage 3: Quest is already completed
    if (global.story_flags.villager_quest_stage == 2) {
        return [
            "Thanks again for your help!",
            "Beautiful day, isn't it?"
        ];
    }
    
    // Fallback to static text
    return text;
}
```

---

### Option B: Page Arrays mapped to Flag Names (Sleek Data-Driven approach)
If you want to quickly configure simple flags in the Room Editor without writing complex GML code for every NPC, you can define different dialogue groups directly in the Create Event or Creation Code:

```gml
// Set up dialogue stages
text_default = ["Hello there."];
text_after_quest = ["Thank you again!"];

get_dialogue = function() {
    if (global.story_flags.boss_defeated) {
        return text_after_quest;
    }
    return text_default;
}
```

---

## Step 3: Trigger Dialogue from the Player

Now, we update the player's interaction check code (from your interaction system) to call the `get_dialogue()` function on the target instance instead of copying the static `text` variable.

In the Player **Step Event** (updating the key press condition):

```gml
if (keyboard_check_pressed(ord("E"))) {
    var _check_dist = 12;
    var _target_x = x + (facing_x * _check_dist);
    var _target_y = y + (facing_y * _check_dist);
    
    var _inst = instance_position(_target_x, _target_y, obj_interactable);
    
    if (_inst != noone) {
        if (!instance_exists(obj_textbox)) {
            var _tb = instance_create_layer(x, y, "Instances", obj_textbox);
            
            // Check if the interactable has a dynamic dialogue function
            if (variable_instance_exists(_inst, "get_dialogue")) {
                _tb.text = _inst.get_dialogue();
            } else {
                // Fallback to static text array if no dynamic logic exists
                _tb.text = _inst.text;
            }
        }
    }
}
```

---

## Practical Event Example: Updating Flags in the Game

When a player triggers an action in the world (e.g., collecting a key, defeating a boss, or touching a checkpoint), you simply update the global story flag struct:

```gml
// Inside a chest's interaction code or a key item's collision event:
global.story_flags.has_key = true;
show_debug_message("Quest Flag Updated: Player picked up the key.");
```

The next time the player approaches the NPC and presses `E`, the NPC's `get_dialogue()` script automatically evaluates `global.story_flags.has_key` as `true` and returns the new dialogue pages.
