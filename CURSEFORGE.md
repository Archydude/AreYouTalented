# Are You Talented?: CurseForge upload sheet

What to type into each CurseForge field, ready to copy and paste. The steps for a first upload and for releasing an update are in [UPLOADING.md](../UPLOADING.md).

Update this sheet with every release: the zip, the display name and the changelog, and rewrite the description so it covers everything in the new version.

## A. Project form

**Project name**
```
Are You Talented?
```

**Summary**
```
Shows each party and raid member's talent spec on their frame, as the icon of the talent tree they put the most points in, and any player's spec on their tooltip. No inspecting, no clicking. For WoW Forever.
```

**Main category:** `Unit Frames`
**Additional categories:** `Tooltip`

**License:** `MIT License`

**Logo / avatar:** `AreYouTalented\images\logo-v2.png` (the newer one; `logo-v1.png` is the first)

**Description** (paste everything between the lines)

---
```markdown
## See your group's specs at a glance

Are You Talented? puts each party and raid member's spec right on their frame: the icon of the talent tree they put the most points in. No inspecting, no clicking. Made for **WoW Forever**.

### Know who does what
- Is the druid healing or tanking? Is the warrior Protection or Fury? One look at the frames tells you.
- Each member's spec shows a few seconds after they join, even when they're far away. A full raid takes about a minute.
- A grey question mark marks a member whose talents haven't been read yet.

### On party and raid frames
- **Spec icon:** the talent tree's own icon, as in the talent window.
- **Party frames, both kinds:** beside the standard ones, and inside the raid-style ones, which show your own spec too.
- **Raid frames:** inside each member's frame, sized to the frame, with groups kept together or combined.
- You pick which side of a standard party frame the icon goes on, and how big it is.

### On tooltips
- Hover any player, in your group or not, to see their spec's **icon, name and talent points**, like "Fury (5/41/5)".
- Size up a stranger before you invite them.
- For players outside your group, the line shows a moment after the mouse settles on them.
- Each can be turned off.

### Stays up to date
- Talents refresh periodically while you're grouped, and on every ready check, so a respec shows soon after.
- A spec stays on the frame when the member goes offline, and after you reload.

### Good to know
- **/ayt** opens options. **/ayt list** prints a group spec **Summary** count plus each member's spec in chat.
- Talents are read while you're out of combat. Someone who joins mid-fight gets their icon when it ends.
- A member with no talent points spent gets no icon. With the same points in two trees, the first one shows.
- Players the game doesn't let you inspect get no tooltip line.

This addon was made with AI.

**Feedback, suggestions, and bug reports are welcome** in the comments or by sending me a message on Discord.
```
---

**Source / Issues links:** `https://github.com/Archydude/AreYouTalented` and `https://github.com/Archydude/AreYouTalented/issues`

## B. Upload File form

**File:** `dist\AreYouTalented-1.3.2.zip`

**Display name**
```
Are You Talented? 1.3.2
```

**Release type:** `Release`

**Game versions:** Forever `1.60.1`.

**Changelog** (paste only the newest part; paste older parts too if they never went up)
```markdown
1.3.2
- Fixed: typing in the search box of the game's options (Esc > Options) could show the error "AddOn 'AreYouTalented' tried to call the protected function 'IsUserOAuthed()'".

1.3.1
- Fixed: leaving a party or raid no longer interrupts checking another player's spec outside your group, and the inspect window is left clean when you open it yourself.
- Fixed: spec icons on raid frames and raid-style party frames no longer sit over debuffs, role icons, or ready-check icons.
- Fixed: the "Players outside your group too" option now dims cleanly when player tooltips are turned off.

1.3.0
- **Spec icon on tooltips:** player tooltips now show the spec's icon next to its name and talent point breakdown.
- **Group summary in `/ayt list`:** listing your party or raid now starts with a count of each spec in the group, like `Summary: 2 Fury · 1 Arms`.
- Fixed: failed talent checks retry promptly instead of waiting 5 minutes, brushing your mouse over another player no longer overrides your current target's check, and a player's tooltip updates live if they respec while you're hovering them.

1.2.1
- The spec icon on raid frames and raid-style party frames now sizes itself from the frame: about a third of its height, so it stays in proportion whatever size your frames are. A smaller **Icon size** shrinks it.

1.2.0
- Now works in raids: each raid member's spec icon shows on their raid frame, whether you keep groups together or combine them.
- In a raid, everyone's talents are read within about a minute, then again every five minutes and on every ready check.
- Two options are renamed to match: **Show specs on party and raid frames** and **Players outside your group too**.

1.1.0
- Player tooltips now show the spec of any player you point at or target, not only your party members. The line appears a moment after the mouse settles on them, while you're out of combat.
- New option: **Players outside your party too**, on by default. Turn it off to keep the tooltip line to your party.

1.0.1
- The spec's name and the talent points no longer show next to the icon on party frames: the icon alone tells the spec. The member's tooltip still has the name and the points. The two options for them are gone.

1.0.0
- First release: see each party member's spec on their party frame, as the icon of the talent tree they put the most points in.
- The spec's name next to the icon, like "Fury", and the points in each tree, like "5/41/5", each one an option.
- Works on both kinds of party frames. Raid-style party frames show the icon inside the frame, and show your own spec too.
- Pick the icon's side and size on the options page.
- Player tooltips of your party members get a line with their spec and points.
- `/ayt list` writes your party's specs in chat, and `/ayt refresh` reads everyone's talents again.
```
