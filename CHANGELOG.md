# Stalker Base Building - Changelog

## v1.0.1 — Placement Hologram Fix

- **Placement hologram no longer collides with the world**: newer modded exes give a level script attachment a live, unfrozen physics body and make it collidable, so the hologram fell into and ground against the world while placing, Hideout Furniture's placement rays hit it, and models with many collision shapes (gun racks) dropped the game to a few FPS. The hologram script now freezes the hologram's body, drops all its contacts, and turns off its ray-pick, obstacle and camera collision (`ph_freeze`, `set_ph_contact_callback`, `set_collidable`, `set_obstacle`, `set_cam_collide`). Each call is skipped on exes that lack it.

## v1.0.0

First release: the building system of Homestead v1.4.4 as a standalone mod.

- 24 building pieces (foundations, floors, walls, stairs, roofs) with their workbench recipes in the Hideout Furniture crafting menu.
- Snapping, the placement hologram, and frozen pieces with solid colliders.
- Its own MCM page, *Stalker Base Building*. Its settings and text ids are separate from Homestead's, so the two never overwrite each other's settings.
