# GitHub Copilot Instructions for Mercenaries For Me (Continued) Mod

## Mod Overview and Purpose

Mercenaries For Me (Continued) is an update of aRandomKiwis mod based on the 1.5 version by Ionfrigate12345. The mod allows players to hire and rent mercenaries in a modern or medieval setting. Players can earn money by renting out their colonists as mercenaries and can use mercenaries for various tasks such as military campaigns, bug hives, raids, or temporarily reinforcing regular forces on a new colony. The mod is compatible with C.E (Combat Extended) and fully customizable.

## Key Features and Systems

- Hire and rent mercenaries in modern or medieval settings.
- Earn money by renting out colonists as mercenaries.
- Use mercenaries for various tasks such as military campaigns, bug hives, raids, or temporarily reinforcing regular forces on a new colony.
- Supports other mods weapons and gears for the generation of mercenaries.
- Fully customizable.
- C.E compatible.

## Coding Patterns and Conventions

- Follow the standard RimWorld coding patterns and conventions.
- Use XML integration for mod definitions.
- Use Harmony patching for mod functionality.

## XML Integration

The mod uses XML integration for mod definitions. The XML files are located in the `Defs` folder of the mod. The main XML files are:

- `CustomChoiceLetters.xml` - Defines custom choice letters.
- `FactionDefs\Factions_Misc.xml` - Defines faction definitions and kind definitions.
- `Incidents\Incidents.xml` - Defines incident definitions and letter definitions.
- `JobDefs\Jobs_Work.xml` - Defines job definitions.
- `MainButtonDefs\MainButtons.xml` - Defines main button definitions.

## Harmony Patching

The mod uses Harmony patching for mod functionality. The Harmony patching is done in the C# files of the mod. The main C# files are located in the `Source` folder of the mod. The main C# files are:

- `Alerts\Alert_PlannedDeliveryStuffAndGuarantee.cs` - Defines an alert for planned delivery of stuff and guarantee.
- `Alerts\Alert_PlannedMedievalDeliveryCaravan.cs` - Defines an alert for planned medieval delivery caravan.
- `Alerts\Alert_PlannedMercDelivery.cs` - Defines an alert for planned mercenary delivery.
- `Alerts\Alert_PlannedRentedMercReturn.cs` - Defines an alert for planned rented mercenary return.
- `Alerts\Alert_PlannedPowerBeam.cs` - Defines an alert for planned power beam.

## Suggestions for Copilot

- Use Copilot to generate XML definitions for new mod features.
- Use Copilot to generate Harmony patches for new mod features.
- Use Copilot to generate C# code for new mod features.

# Conclusion

Mercenaries For Me (Continued) is a great mod for players who want to hire and rent mercenaries in a modern or medieval setting. The mod is fully customizable and supports other mods weapons and gears for the generation of mercenaries. The mod uses XML integration for mod definitions and Harmony patching for mod functionality. GitHub Copilot can be a great tool for generating XML definitions, Harmony patches, and C# code for new mod features.

## Project Solution Guidelines
- Relevant mod XML files are included as Solution Items under the solution folder named XML, these can be read and modified from within the solution.
- Use these in-solution XML files as the primary files for reference and modification.
- The `.github/copilot-instructions.md` file is included in the solution under the `.github` solution folder, so it should be read/modified from within the solution instead of using paths outside the solution. Update this file once only, as it and the parent-path solution reference point to the same file in this workspace.
- When making functional changes in this mod, ensure the documented features stay in sync with implementation; use the in-solution `.github` copy as the primary file.
- In the solution is also a project called Assembly-CSharp, containing a read-only version of the decompiled game source, for reference and debugging purposes.
- For any new documentation, update this copilot-instructions.md file rather than creating separate documentation files.


## Temporary files

- Do not create temporary files, build output, test artifacts, or Copilot session
  folders inside the mod root.
- Store temporary artifacts under `%USERPROFILE%\CopilotTemp\[modname]`.
- Direct build and test output there as well, without changing project settings.
- Clean up task-specific temporary artifacts when finished.

## Hard rules (must follow)
- Do NOT run commands that modify the repo (no git commit, git apply, dotnet format) unless explicitly asked.
- Prefer minimal reads: read only the smallest code region needed (around the suspicious lines).
- When mentioning SonarQube issues, automatically use the SonarQube MCP service to fetch and address issues instead of making inferred fixes without querying SonarQube first.
- When mentioning the rimworld log, automatically use the Rimworld MCP service to fetch the log.

