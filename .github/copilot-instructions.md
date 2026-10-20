# Copilot Instructions for No Vanilla Weapons Mod

## Mod Overview and Purpose

The "No Vanilla Weapons" mod is designed to enhance gameplay in RimWorld by removing all vanilla weapons from the game. This mod provides players with the option to truly explore and enjoy modded weapons without the interference of vanilla ones. Players can selectively remove specific categories of weapons—ranged, melee, or grenades—using the mod options available. The mod sets weapon properties in a way that prevents them from spawning or being usable by any faction, ensuring a purely modded weapon experience. 

Key aspects of the mod include:
- Preventing new vanilla weapons from appearing in the game world.
- Maintaining game stability by making smart property adjustments rather than outright deletion.
- Ensuring that vanilla base-classes remain untouched for compatibility with other mods.

## Key Features and Systems

- **Selective Weapon Removal:** Through mod settings, users can choose which categories of vanilla weapons to disable, allowing for customization of gameplay experience.
- **Non-Destructive Changes:** Vanilla weapons are not removed from existing saves or pre-defined scenarios but are prevented from spawning subsequently. This approach minimizes potential game errors.
- **Mod Compatibility:** Ensures that the mod does not interfere with the extensibility of other mods by leaving base-classes unchanged.

## Coding Patterns and Conventions

- **C# Code Structure:** The project is comprised of three primary C# files. Each serves a distinct purpose in the mod’s architecture, such as settings management and mod initialization.
- **Class Naming:** Classes are named distinctly to reflect their function within the mod: `NoVanillaWeapons`, `NoVanillaWeaponsSettings`, and `NoVanillaWeaponsMod`.
- **Method Naming Conventions:** Methods follow PascalCase and clearly denote their actions, like `DoSettingsWindowContents` and `ExposeData`.

## XML Integration

- At present, the mod does not employ XML definitions. However, consider utilizing XML for future expansions or integration points to manage complex data-driven configurations easily.

## Harmony Patching

- **Implementation Approach:** The mod does not currently employ Harmony patches, as its functionality is achieved primarily through C# scripting and settings manipulation.
- **Harmony Utilization Suggestions:** Future enhancements could involve Harmony patches to intercept and modify game behaviors more dynamically, especially if deeper integrations or event hooks become necessary.

## Suggestions for Copilot

- **Expand Functionality:** Utilize Copilot to suggest code snippets for user interface improvements or for handling new mod settings features more efficiently.
- **Error Handling Improvements:** Encourage Copilot to provide robust error handling codes to ensure graceful degradation if unexpected behaviors occur.
- **Performance Optimization:** Seek optimization suggestions from Copilot, particularly around iteration and conditional logic used in weapon property modifications.

By following this structured approach, developers can maintain clarity and consistency within the mod's codebase, while leveraging tools like GitHub Copilot to enhance productivity and code quality.

## Project Solution Guidelines
- Relevant mod XML files are included as Solution Items under the solution folder named XML, these can be read and modified from within the solution.
- Use these in-solution XML files as the primary files for reference and modification.
- The `.github/copilot-instructions.md` file is included in the solution under the `.github` solution folder, so it should be read/modified from within the solution instead of using paths outside the solution. Update this file once only, as it and the parent-path solution reference point to the same file in this workspace.
- When making functional changes in this mod, ensure the documented features stay in sync with implementation; use the in-solution `.github` copy as the primary file.
- In the solution is also a project called Assembly-CSharp, containing a read-only version of the decompiled game source, for reference and debugging purposes.
- For any new documentation, update this copilot-instructions.md file rather than creating separate documentation files.


## Hard rules (must follow)
- Do NOT run commands that modify the repo (no git commit, git apply, dotnet format) unless explicitly asked.
- Prefer minimal reads: read only the smallest code region needed (around the suspicious lines).
- When mentioning SonarQube issues, automatically use the SonarQube MCP service to fetch and address issues instead of making inferred fixes without querying SonarQube first.
- When mentioning the rimworld log, automatically use the Rimworld MCP service to fetch the log.

