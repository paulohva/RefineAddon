# Changelog

All notable changes to Refine (called SpellbookRefresh up to 1.0.0) are listed here.

## Unreleased

## 1.2.8

- In the game's AddOns list, with Zul's Toolkit installed, it's listed inside Zul's Toolkit (as Spoken's
  modules are). It still works on its own: without the toolkit it's listed by itself.

## 1.2.7

- Zul's Toolkit's mark on the icon is bigger, the same as on CurseForge.

## 1.2.6

- The icon (in the game's AddOns list and in Zul's Toolkit's window) carries Zul's Toolkit's mark
  in the bottom-right corner, as on CurseForge.

## 1.2.5

- Part of [Zul's Toolkit](https://www.curseforge.com/wow/addons/zuls-toolkit), a set of small
  quality-of-life addons: in the game's AddOns list it's now under "Zul's Toolkit", and on
  CurseForge the toolkit shows up as an optional dependency. The addon works as before without it.

## 1.2.4

- A new icon: the addon list's and the ignored spells window's portrait.
- `/refine open` opens the ignored spells window (`/refine ignored` still works).
- `/refine` lists only the everyday commands; `/refine advanced` lists them all, with `trainer`,
  `diag` and `debug`.

## 1.2.3

- The ignored spells window's portrait is centred in its circle (it sat a little low).

## 1.2.2

- A new, hand-painted icon.
- The ignored spells window's portrait shows the whole logo, centred, instead of a zoomed-in part of
  it.

## 1.2.1

- The ignored spells window shows each spell's icon next to its name, and the spell's tooltip when you
  point at it, so spells with similar names are easy to tell apart.

## 1.2.0

- The button only shows when there's something to do: the orange refresh symbol with a count when
  spells can be updated, or the golden check with the (i) when your bars are up to date but some
  class spells aren't on any bar. When there's nothing left, it disappears.
- A small window to choose the spells to ignore: the class spells that aren't on any bar, each
  with a check box. Right-click the button or type `/refine ignored` to open it, so it works even
  while the button is away. It replaces the right-click menu.

## 1.1.0

- New name: SpellbookRefresh is now **Refine**. Its folder is now `Refine` and its command
  `/refine`; if you had SpellbookRefresh, remove its old folder. Ignored spells start over.
- A new button: a small square button at the top right of the spellbook page, on the line of the
  title. It shows a golden check when your bars are up to date, and an orange refresh symbol, with
  a count, when spells can be updated; the (i) shows in its corner.

## 1.0.0

- First release: a button in the spellbook that puts the highest rank of your spells on your action
  bars. It's green when every spell on your bars is at its highest rank, and orange, with a count,
  when some can be updated.
- When a spell is on your bars in more than one rank, only the highest one is updated; lower ranks
  you keep on purpose stay.
- A small (i) on the button while some of your class spells aren't on any bar. Its tooltip lists
  them; right-click the button to ignore them.
- One chat line after the trainer when spells on your bars got a new rank (`/sbr trainer` turns it
  off).
- English and Português (Brasil).
