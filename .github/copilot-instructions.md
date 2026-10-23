# GitHub Copilot Instructions for BoomMod Expanded

## Mod Overview and Purpose

**BoomMod Expanded** is a mod for RimWorld, designed to enhance the game's explosive mechanics related to creatures' deaths. Originally a fork of Jaxe's BoomMod, this version extends the functionality to all pawns that explode upon death, such as the BoomBat from Vanilla Animals Expanded — Australia. The mod's primary purpose is to add an additional layer of strategy when dealing with explosive creatures by customizing the conditions that trigger their detonation.

## Key Features and Systems

- **Explosion Conditions**: The mod introduces options that allow explosions to trigger only under specific conditions, such as a gunshot, burn, another explosion, or if the creature is already on fire.
- **Compatibility**: BoomMod Expanded is designed to work seamlessly with the "Predators Hunt Boom Critters" mod by velcroboy333.
- **Expanded Hediff Support**: Integration with explosion hediffs added by the Vanilla Expanded series and Alpha Genes, enhancing the mod's versatility and compatibility with popular expansions.

## Coding Patterns and Conventions

- **C# Coding Standards**: The mod follows typical C# coding conventions, including proper naming conventions for methods and classes.
- **Class Organization**: The source files are neatly organized into types such as `DeathActionWorker_Explosion`, `BoomModExpandedSettings`, and `HediffComp_Exploder_Notify_PawnDied`, each responsible for different aspects of the mod's functionality.
- **Method Use**: Key methods include prefixes and target methods that are used for Harmony patching and customization of in-game actions related to death explosions.

## XML Integration

- Although the current version of BoomMod Expanded does not include XML file modifications, the system is prepared for integration if future updates require XML-based configurations or definitions.
- XML can be potentially used for configuration files or additional game object definitions, if needed in later versions.

## Harmony Patching

- **Library**: The mod relies on the `Harmony` library, defined as a dependency (brrainz.harmony), to inject additional behaviors into the game's runtime.
- **Patching Techniques**:
  - The `DeathActionWorker_Explosion` and `HediffComp_Exploder_Notify_PawnDied` classes utilize prefix patches to modify the conditions under which explosions occur.
  - The `GenericPatch` method in `BoomModExpanded` consolidates patching logic for streamlined maintenance and readability.

## Suggestions for Copilot

- **Code Completion**: Leverage Copilot to provide suggestions for method implementations, especially for complex Harmony patches that require precise method targeting and conditional logic.
- **Refactoring**: Use Copilot to assist with refactoring code for better performance and readability, such as optimizing loop structures or condition checks in explosion conditions.
- **Testing**:
  - Generate unit tests using Copilot to ensure that explosion conditions trigger accurately based on various input parameters and scenarios.
  - Automate compatibility checks with other mods using AI-generated test cases.
- **Documentation Generation**: Utilize Copilot to draft documentation comments for methods and classes, ensuring comprehensive inline code documentation for future maintenance.

By following these instructions, developers can effectively use Copilot to enhance the coding process for BoomMod Expanded, ensuring robust integration with RimWorld's base game and other mods.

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

