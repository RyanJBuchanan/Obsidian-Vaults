# Dialogue Interaction System Guide

This guide details how to implement an interaction system in GameMaker Studio 2 to trigger `obj_textbox` dialogue boxes when the player approaches an NPC or interactable object (like a chest or sign) and presses an interaction key.

---

## Step 1: Create the Interactable Object

Create a new object named `obj_interactable`. This will act as the parent/base object for all signs, chest objects, and NPCs in the game.

### Create Event (`Create_0.gml`)
Initialize the default dialogue text. This text can be customized or overridden in the Room Editor for each instance.
```gml
// Default dialogue text (customizable per instance in Room Editor)
text = [
    "This is a default message.",
    "Double-click this instance in the Room Editor to customize its dialogue!"
];
```

---

## Step 2: Implement Player Interaction Detection

In the Step Event of your player object (`obj_player`), add one of the following detection approaches before your movement freeze code.

### Option A: Proximity Check (Simplest)
This option checks if there is an interactable object anywhere within a close circle around the player.

> [!TIP]
> This is best for simple pixel art games where the player can talk to NPCs or read signs simply by standing close to them, regardless of which way they are facing.

```gml
// Check for interaction key press (e.g., "E")
if (keyboard_check_pressed(ord("E"))) {
    var _interact_range = 16; // Distance in pixels
    var _inst = instance_nearest(x, y, obj_interactable);
    
    // Check if an interactable exists and is within range
    if (_inst != noone && point_distance(x, y, _inst.x, _inst.y) <= _interact_range) {
        // Only trigger dialogue if a textbox does not already exist
        if (!instance_exists(obj_textbox)) {
            var _tb = instance_create_layer(x, y, "Instances", obj_textbox);
            // Copy the interactable's dialogue text array to the textbox instance
            _tb.text = _inst.text;
        }
    }
}
```

---

### Option B: Facing-Direction Check (Classic RPG Style)
This option projects a small ray/check box in front of the player based on which direction they are facing. The player must be facing the object directly to interact with it.

#### 1. Initialize variables in Player Create Event (`Create_0.gml`):
```gml
facing_x = 0;
facing_y = 1; // Default facing down
```

#### 2. Update facing vectors in Player Step Event (`Step_0.gml`):
Update these values inside your movement block where input vectors `mx` and `my` are non-zero:
```gml
// Update facing direction when actively moving
if (mx != 0 || my != 0) {
    facing_x = mx;
    facing_y = my;
}
```

#### 3. Add Key Check in Player Step Event (`Step_0.gml`):
```gml
// Check for interaction key press (e.g., "E")
if (keyboard_check_pressed(ord("E"))) {
    // Project a point 12 pixels in front of the player's position
    var _check_dist = 12;
    var _target_x = x + (facing_x * _check_dist);
    var _target_y = y + (facing_y * _check_dist);
    
    // Check for a collision at that specific spot
    var _inst = instance_position(_target_x, _target_y, obj_interactable);
    
    if (_inst != noone) {
        if (!instance_exists(obj_textbox)) {
            var _tb = instance_create_layer(x, y, "Instances", obj_textbox);
            _tb.text = _inst.text;
        }
    }
}
```

---

## Step 3: Customizing Text in the Room Editor

To avoid having to create a separate object resource for every NPC or sign, use GameMaker's **Instance Variables** or **Creation Code** to customize text fields per instance:

1. Open your room asset (`rm_test`).
2. Drag `obj_interactable` onto the room editor canvas.
3. Double-click or right-click the placed instance and select **Variables** (or **Creation Code**).
4. Override the `text` array specifically for that instance:
   ```gml
   text = [
       "Hi there! Welcome to the village.",
       "Feel free to explore and talk to everyone!"
   ];
   ```

> [!IMPORTANT]
> If you have separate assets for NPCs (e.g., `obj_merchant`, `obj_villager`), make sure to set `obj_interactable` as their **Parent** object in the GameMaker IDE so they inherit this interaction behavior automatically!
