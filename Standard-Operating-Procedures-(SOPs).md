This is a collection of standards that we in reforged fleshed out internally over time and want to follow.
The goal is to 
- have a consistent readable code base
  - as we are open source and as reforged is meant to be very moddable and compatible it's required that modders can navigate and understand the code
- while still acknowledge grey areas
  - regularly it is not clear when to use which style of formatting or naming. In those cases it can be up to the modders discretion

**Guidelines** are rules that are mostly set in stone for the time being because the vast majority of members decided for that.
**Recommendations** are rules that often correct to do but not always. They tap into a grey area where either way could be right. When in doubt, follow recommendations (unless there was a guideline for that)

# Code

## General

### Guidelines
- If nothing else says otherwise, follow vanilla standards
- we use tabs instead of spaces
- global table is always references by `::`
- functions or members of the class we are in are always explicitly referenced by `this.`
- The last element of arrays where each element has its own line should always end with a comma
  - this will improve the commit history when adding, removing, or sorting elements in an array
  - and reduce compile errors from otherwise missing commas after sorting arrays
- A comparison/operation between exactly two variables or functions that is returned should not have brackets
  - Example: `return this.skill.isUsable() && !this.getContainer().hasSkill("effects.rf_bearded_blade");`

### Recommendation
- Additional optional brackets can improve the readability of long conditions or operations
- A very long `if` can often be made more readable by splitting its condition into different lines`
- A long `if` can sometimes be made more readable by splitting its condition into separate `if` guards

## Naming Conventions

- New Content scripts introduced by us that are placed in vanilla directories alongside vanilla content has to contain an `rf` somewhere in the name, usually at the start

## IDs

Every tooltip line has an id, in Vanilla this however has no purpose. Only with modding that id can be used to efficiently find an entry within a tooltip in order to delete or change it

### Guidelines
- every tooltip line that we add have a unique ID which is not yet used by vanilla or reforged
- those ids being hard-coded, so that modders can look them up with 100% certainty in the source code

### Recommendation:
- the ids for effects should start at 10
- Warnings and other misc lines start at 20

## Order

- Code in BB Classes should be ordered and separated by comments to improve readability by modder
  - now a Modder can stop scrolling down once they reach `// New Functions` in order to understand on a high level, what the script is doing. 
  - if they want to look up the definition of a function they know exactly in which repository to look for it (either vanilla, msu or somewhere within reforged)

### Guidelines
1. member variables `this.m`
2. create function

### Recommendation
3. all other vanilla functions/function hooks
4. If MSU functions are touched:
  4.1 a comment saying `// MSU Functions`
  4.2 all MSU functions/function hooks
5. If functions by other utility mods are touched:
  5.1 a comment introducing that section
  5.2 all functions/hooks for those utility mods
6. If new functions are introduced
  6.1 a comment saying `// New Functions`
  6.2 all new functions introduced by this script

# Ingame Text

## Tooltips

### Guidelines
- We use `more/less` whenever possible for multiplicative changes.
- Additive changes use `+/-` or `gain/lose`
- Numbers for effects that are positive for the receiver are colored green. If negative for the receiver they are colored red. 
  - It doesn't matter whether those numbers are added or subtracted to a stat

# Commits

# Comments
> More comments is always better

### Guidelines
- If the ingame name of an entity is different from the name of its script then that name must exist as a comment somewhere in that script
  - Otherwise it is very hard for any modder to find the script that corresponds to the ingame name because it currently just leads to an array with no further comments
- If a hook overwrites a vanilla function (not calling the base function) then a comment is needed that explains what effect is now lost and no longer happening because of that

### Recommendations
- If a hook changes specific stats compared to vanilla via changing member variables in the create function then a comment must be added which states what the vanilla value was
