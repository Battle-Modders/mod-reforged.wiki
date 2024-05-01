This is a collection of standards that we in Reforged fleshed out internally over time and want to follow.
The goal is to 
- have a consistent readable code base
  - as we are open source and as Reforged is meant to be very moddable and compatible it's required that modders can navigate and understand the code
- while still acknowledge grey areas
  - sometimes it is not clear when to use which style of formatting or naming. In those cases it can be up to the modder's discretion

**Guidelines** are rules that are mostly set in stone for the time being because the vast majority of members decided for that.
**Recommendations** are vague rules that are sometimes correct to do but not always. They tap into a grey area where either way could be right.

# Code

## General

### Guidelines
- If nothing else says otherwise, follow vanilla standards.
- All code must be properly indented. We use tabs for indenting (equivalent to 4 spaces).
- Use `this.` notation to access something in the current class/table or up its chain of inheritance, and use `::` when accessing the global root table.
- Statements must end with semi-colons.
- Curly braces always start on a new line, except when defining an in-line function or when defining tables.
- Add a space after keywords, except for function definitions: e.g. `for (` instead of `for(`
- In function definitions, add a space before the first argument and after the last argument e.g. `function( _arg1, _arg2 )`.
- Function arguments start with _.
- When defining Squirrel classes, the non-static class members must be initialized to null and then set to their desired values in the constructor.
- The last element of arrays where each element has its own line should always end with a comma (this will improve the commit history when adding, removing, or sorting elements in an array)

### Recommendation
- Variable and function names must be descriptive, understandable and identifiable.
- Use `!` instead of `== false`.

## Naming Conventions

- New files introduced by us that are placed in vanilla directories are prefixed with `rf_`. However, this prefix may not necessarily be at the start of the file name if vanilla has a set prefix that they use for those file types e.g. in the case of perks `perk_rf_death_dealer`. In these cases we use the prefix used by vanilla and insert `rf_` after it.

## IDs

Every entry in tooltips has an `id`. In Vanilla, however, this isn't used for anything. In modding that id can be used to efficiently to find an entry within a tooltip in order to delete or edit it.

### Guidelines
- Every tooltip entry that we add must have a unique ID which is not yet used by vanilla or Reforged.

### Recommendation:
- The ids for effects should start at 10.
- Warnings and other misc lines start at 20.
- Ids of entries added to other skills' tooltips via the MSU `onQueryTooltip` function start at 100.

## Order

### Guidelines

The order of functions declared in `.nut` scripts should have the `m` table at the top, followed by the `create` function and then other functions.

# Ingame Text

## Tooltips

### Guidelines
- We use `more/less` whenever possible for multiplicatively stacking multipliers e.g. `10% more Melee Skill`.
- Additive changes use `+/-` followed by the number e.g. `+10` Melee Skill or `+10%` Melee Skill for additively stacking multipliers.
- Numbers for effects that are beneficial for the receiver are colored green. If detrimental for the receiver they are colored red.
  - It doesn't matter whether those numbers are added or subtracted to a stat.

# Git

## General

### Guidelines
- Every feature or fix should have its own branch.
- You should always branch off of the development branch.
- When you think your branch is ready to be merged, create a Pull Request via GitHub to merge it into the development branch.
- When force pushing, always use `force push-with-lease` to make sure that you don't overwrite changes by another person.
  - For example, you want to add a new item or event, create a separate branch for it and implement it there. 
  - Similarly you want to fix something, create a branch for it

### Recommendation
- If the fix is small and you are really sure it works then you can commit it directly onto the development branch
- Do not force push onto the development branch unless the other active members are online and you have verified it with them that it is safe to do so.

## Pull Requests

### Guidelines
- Pull Requests are to be merged via Rebase and Merge if you want to keep all commits from the branch or if the branch has only a single commit. In this case the branch must have cleaned up and meaningful commits i.e. squash bloat commits into one commit (e.g. a commit that adds a feature, and a latter commit that fixes one line of code in the same feature should be squashed as a single feature commit before merging).
- Pull Requests can be merged via Squash and Merge if you don't want all the commits from the branch and instead want to merge it all into a single commit.
- Do NOT resolve conflicts via GitHub
  - If the PR shows a conflict, then go to Sublime Merge (or your git software) and rebase the branch manually onto the target branch, resolve the conflicts, then force push the branch. Then go to the PR and merge.
- Once a branch has been successfully merged, delete that branch.

## Commits Messages

### Guidelines
- Follow "Conventional Commits" guidelines (https://www.conventionalcommits.org/en/v1.0.0/)

# Comments
> More comments is always better

### Guidelines
- If a hook overwrites a vanilla function (not calling the base function) then a comment is needed that explains what effect is now lost and no longer happening because of that.
- If a hook changes specific stats compared to vanilla via changing member variables in the create function then a comment must be added which states what the vanilla value was.

### Recommendations
- If the in-game name of an entity is different from the name of its script then that name should exist as a comment somewhere in that script
  - Otherwise it is very hard for any modder to find the script that corresponds to the ingame name because it currently just leads to an array with no further comments
- Add comments where appropriate to describe code whose purpose is unclear or difficult to infer.
- When declaring non-vanilla functions inside script files add comments to specify which which library they belong to e.g. MSU, Reforged or other mod. Example:
```squirrel
function getTooltip()
{  
  // content here
}

// MSU function
function onAnySkillExecuted( _skill, _targetTile, _targetEntity, _forFree )
{
  // content here
}
```
