---
name: unity-project-guidelines
description: General design rules for Unity projects. Use when deciding how to reference or load assets, or how to build UI and on-screen visuals, in a Unity project.
---

# Unity project guidelines

## Avoid the Resources folder

Unity's own best-practice guide discourages `Resources`. Do not put assets in a
`Resources` folder or call `Resources.Load` unless the user asks for it.

Reach assets through references instead:

- A serialized field on a component in the scene or a prefab.
- A ScriptableObject that holds the references (a catalog of prefabs, clips,
  materials…), itself referenced from the scene.
- Addressables, when assets really must be loaded on demand.

Editor-only code may use `AssetDatabase`.

## Use UI Toolkit for UI only

UI Toolkit can build a whole game the way a web page is built, but that gives
up what Unity offers: shaders, lighting, post-processing, and depth ordering
against the rest of the scene.

- Use UI Toolkit for UI: menus, HUD, text, buttons, dialogs.
- Render everything else — characters, items, backgrounds, effects — as scene
  objects (`SpriteRenderer`, meshes, particles). In a 2D game too, a sprite is
  a GameObject, not a `VisualElement`.
