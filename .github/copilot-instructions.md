# Copilot Instructions for "Mercenaries For Me (Continued)"

## Mod Overview and Purpose
"Mercenaries For Me (Continued)" is an updated version of the mod originally created by aRandomKiwi and based on the 1.5 version by Ionfrigate12345. It allows players to hire and rent mercenaries in RimWorld, providing options for both modern/futuristic and medieval settings. The mod is compatible with saved games and supports customization. It integrates with the Faction Discovery mod and is also compatible with Combat Extended (CE).

## Key Features and Systems
- **Mercenary Contracts:** Hire mercenaries as soldiers or workers (artists, farmers, scientists, etc.). Contracts are not restricted to military roles.
- **Modern and Medieval Modes:** Automatically switch between modes based on the colony's research level.
- **Customization and Compatibility:** Support for other mods' weapons and gear. Fully customizable options for mercenaries.
- **USFM and Iron Alliance:** Engage with the United Space Force Mercenaries and the medieval Iron Alliance for mercenary services.
- **Payment and Logistics:** Manage payments via caravans dispatched with silver to specified "place of payment" locations.
- **Event-Driven Systems:** Unique events such as mercenary raids, counter-offers, deaths, and more.

## Coding Patterns and Conventions
- **Class Structure:** Each alert or interface is encapsulated within its own class, derived from either `Alert` or `Window`, ensuring modular and maintainable code.
- **Method Naming:** Follow a consistent naming pattern using camelCase for method names and PascalCase for class names, ensuring clarity and consistency.
- **Encapsulation:** Keep data and methods private unless they need to be accessed externally, following C# best practices.

## XML Integration
- The mod leverages XML for defining static data such as mercenary types, levels, and default values. Ensure proper XML structure and schema validation to avoid runtime errors.

## Harmony Patching
- **Harmony Usage:** Employ Harmony for non-intrusive code modifications, particularly when altering or extending base game functionality.
- **Patch Targets:** Use precise target methods for patches to minimize side effects and maintain compatibility with other mods.
- **Utility Methods:** Utilize the `HarmonyUtils` internal class for wrapping common Harmony operations and ensuring robustness.

## Suggestions for Copilot
- **Code Generation:** Use Copilot to help generate boilerplate code for new features, especially repetitive class or method patterns.
- **Debugging and Suggestions:** Allow Copilot to assist in identifying potential mistakes or offering refactoring options to clean up existing code.
- **Example Code Blocks:** Copilot can provide example code snippets directly related to RimWorld's modding API to expedite development of features.
- **Testing Automation:** Consider suggestions from Copilot for writing automated tests to ensure the mod's features work as expected under various scenarios.

## Miscellaneous
- Always refer to the FAQ and other documentation provided within the mod package for additional details regarding features and potential troubleshooting steps.
- Utilize Discord channels for error reporting and GitHub repositories for collaborative problem-solving and solutions sharing. Avoid creating discussion threads for bug reports.
- Remember to use RimSort or similar tools to optimize mod load order when testing.

By following these guidelines, you can effectively leverage GitHub Copilot to assist in developing and maintaining the "Mercenaries For Me (Continued)" mod for RimWorld, enhancing both functionality and compatibility with the game's evolving ecosystem.

## Project Solution Guidelines
- Relevant mod XML files are included as Solution Items under the solution folder named XML, these can be read and modified from within the solution.
- Use these in-solution XML files as the primary files for reference and modification.
- The `.github/copilot-instructions.md` file is included in the solution under the `.github` solution folder, so it should be read/modified from within the solution instead of using paths outside the solution. Update this file once only, as it and the parent-path solution reference point to the same file in this workspace.
- When making functional changes in this mod, ensure the documented features stay in sync with implementation; use the in-solution `.github` copy as the primary file.
- In the solution is also a project called Assembly-CSharp, containing a read-only version of the decompiled game source, for reference and debugging purposes.
- For any new documentation, update this copilot-instructions.md file rather than creating separate documentation files.
