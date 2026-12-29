---
name: roblox-studio-items
description: Use whenever the user wants to add or build something in Roblox Studio (UI, shop, HUD, map, lobby, model, pet, weapon, VFX, effect) or asks for a new 3D model or map. Checks the RoLibrary library for a ready item first (imported straight into Studio); what is not there, Claude builds freely.
---
# RoLibrary items

1. First `search` the library (type: ui, map, lobby, model, vfx; add genre and style words). Check a hit with `preview`, then load it into the open Studio with `import`.
2. Logic (saving, shop, rebirth, waves): `search type=note`, read it with `get`, and write the code yourself.
3. Nothing fits, or the user wants something of their own (model, map, UI, effect, sound): build it yourself in the open Studio with the skill `rolibrary-vision`: describe the finished piece first, build it freely, then compare the result with that description and improve it.
4. Pictures as inspiration only if the user asks for a certain look: `reference query="<look>"`.
5. Animations have their own skills: one character clip make-anim, pets and creatures make-pet-anim, cutscenes and motion that looks stiff, choppy or slides rolibrary-clean-motion. Call `setup_check` if something does not connect.
