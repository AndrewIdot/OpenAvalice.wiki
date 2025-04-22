# Global Values
- Global Value 1: Decides how the game will play.
  - `0` is usually the default. Used for time attack.
  - `1` is for Classic Mode.
  - `2` is for Adventure Mode.
  - `-1` is used when selecting a Classic Mode save file.
  - `-2` is used when selecting an Adventure Mode save file.
  - `-4` is used when loading into the `Unlocked!` frame.
# Global Strings
- Global String 1-10: ???, all have the values 0-9 respectively.
- Global String 11: ???, default value of `NewSlot`. I'm not sure if this is used for anything.
- Global String 12: Likely meant for voicelines for different languages, though this never changes. Default value of `eng`.
- Global String 13: The amount of ammo Torque's weapons have. Default string: ` 40 20 20 20 20 20120 10100150 10 20 40 10 20`. 
  - It is formatted like this: Ammo for the corresponding variant and slot, (ie the first value would be the ammo for the Wood Buster, then the Wood Bomb, then the Wood Flyer, etc.). The value cannot exceed 999. If it is smaller than 100, the empty spaces are filled with a space.
