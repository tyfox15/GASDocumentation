# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Purpose

This repository is primarily **documentation** ([README.md](README.md), ~3000 lines) explaining Unreal Engine 4's `GameplayAbilitySystem` plugin (GAS), accompanied by a small **Unreal Engine 4.25 C++ sample project** that demonstrates the concepts in a multiplayer third-person shooter. There is no build/test tooling in the conventional sense — this is not an npm/CMake/Python project. Most "work" here is either:
1. Editing `README.md` prose (fixing typos, clarifying explanations, updating for engine version changes), or
2. Editing the sample game's C++ source under `Source/GASDocumentation/`.

When asked to make documentation changes, edit `README.md` directly — it uses GitHub-flavored Markdown with manual anchor tags (`<a name="...">`) and a hand-maintained Table of Contents; keep anchors and TOC entries in sync with any heading changes.

## Building and Running the Sample Project

There is no CI, lint config, or automated test suite in this repo. The sample project builds only via Unreal Engine tooling:

1. Requires **Unreal Engine 4.25** (see `EngineAssociation` in `GASDocumentation.uproject`) and a C++ toolchain (Visual Studio on Windows, Xcode on Mac).
2. Right-click `GASDocumentation.uproject` → "Generate Visual Studio project files" (or equivalent) to produce IDE project files (not checked into git).
3. Build via the IDE or `UnrealBuildTool`/`RunUAT` from an Unreal Engine install — there are no local build scripts in this repo.
4. Open `GASDocumentation.uproject` in the Unreal Editor to run/test the sample project (PIE — Play In Editor, ideally with 2+ players to exercise networking/replication).

There is no way to compile, lint, or test this project without a full UE4.25 installation; do not attempt to invent build/test commands.

## Module Dependencies

`Source/GASDocumentation/GASDocumentation.Build.cs` declares the module's dependencies. Notably, using GAS in any project requires adding `GameplayAbilities`, `GameplayTags`, and `GameplayTasks` to `PrivateDependencyModuleNames` and enabling the `GameplayAbilities` plugin in the `.uproject` file (see README section 3, "Setting Up a Project Using GAS").

## Sample Project Architecture

The sample project is a small third-person shooter demonstrating GAS end-to-end. Key architectural pattern: **the `AbilitySystemComponent` (ASC) lives on different classes depending on actor type**:
- **Heroes** (`AGDHeroCharacter`, player/AI controlled): ASC and `AttributeSet` live on `AGDPlayerState` (`Public/Player/GDPlayerState.h`) so they persist across character death/respawn. `AGDCharacterBase` only holds `TWeakObjectPtr`s to them, fetched from the `PlayerState`.
- **Minions** (`AGDMinionCharacter`, AI controlled, no respawn): ASC and `AttributeSet` live directly on the `Character` (hard `UPROPERTY` pointers), since there's no PlayerState-backed persistence need.

Both derive from `AGDCharacterBase` (`Source/GASDocumentation/Public/Characters/GDCharacterBase.h`), which centralizes shared logic: granting/removing `CharacterAbilities`, applying `StartupEffects`/`DefaultAttributes`, attribute getters, death/respawn (`Die()`/`FinishDying()`), and hit-react replication.

Class layout under `Source/GASDocumentation/Public|Private/`:
- `Characters/Abilities/` — GAS extension classes: `GDAbilitySystemComponent` (custom ASC, e.g. `ReceiveDamage` delegate), `GDGameplayAbility` (base ability with `AbilityInputID`/`AbilityID` for input binding and passive activation), `GDDamageExecCalculation` (`GameplayEffectExecutionCalculation` for damage-vs-armor math), `GDGA_CharacterJump` (example C++ ability).
  - `AttributeSets/GDAttributeSetBase` — all game `Attributes` (Health, Mana, Stamina, Armor, MoveSpeed, XP, Gold, etc.) plus the meta-attribute `Damage`; uses the `ATTRIBUTE_ACCESSORS` macro and `OnRep_*` functions for replication.
  - `AbilityTasks/` — custom `AbilityTask`s (`GDAT_PlayMontageAndWaitForEvent`, `GDAT_WaitReceiveDamage`).
  - `AsyncTaskAttributeChanged`/`AsyncTaskCooldownChanged`/`AsyncTaskEffectStackChanged` — Blueprint-friendly `UBlueprintAsyncActionBase` wrappers around ASC delegates.
- `Characters/Heroes/` and `Characters/Minions/` — concrete character subclasses; `Heroes/Abilities/GDGA_FireGun` is the hero's C++ gun ability.
- `Player/` — `GDPlayerController`, `GDPlayerState` (hero ASC owner).
- `AI/GDHeroAIController` — AI controller for AI-controlled heroes.
- `UI/` — UMG widget components (`GDHUDWidget`, `GDFloatingStatusBarWidget`, `GDDamageTextWidgetComponent`) reacting to attribute/ability changes via the async task wrappers.
- `GDEngineSubsystem` — calls `UAbilitySystemGlobals::InitGlobalData()` on engine init, which is mandatory (since UE 4.24) for using `TargetData`.
- `GDBlueprintLibrary` — misc Blueprint-callable helpers.
- `GASDocumentation.h` — shared enums (`EGDAbilityInputID` for input-to-ability slot mapping, `EGDHitReactDirection`).

**Naming conventions** (also documented in README §2):
- C++ classes prefixed `GD` (GASDocumentation).
- Blueprint assets: `GA_` = GameplayAbility, `GE_` = GameplayEffect, `GC_` = GameplayCue. Abilities authored in Blueprint use a `_BP` suffix; no suffix means C++ logic.
- `GameplayTags` are declared centrally in `Config/DefaultGameplayTags.ini` (not scattered `FGameplayTag::RequestGameplayTag` string literals) — add new tags there.

## Working in This Repo

- Most contributions are documentation corrections/additions to `README.md`. When editing it, preserve the existing anchor/TOC structure and the terse, reference-style tone of the rest of the document.
- Source changes should follow the existing pattern of putting ASC-related logic on `GDAbilitySystemComponent`/`GDGameplayAbility`/`GDAttributeSetBase` subclasses rather than bypassing them, and should keep the Hero-on-PlayerState vs Minion-on-Character split intact when adding new character types.
- Content/Blueprint assets live under `Content/GASDocumentation/` (plus borrowed assets in `Content/AnimStarterPack`, `Content/FPWeapon`, `Content/ParagonMinions`, `Content/ShooterGame`); these are binary `.uasset`/`.umap` files only editable through the Unreal Editor, not via text tools.
