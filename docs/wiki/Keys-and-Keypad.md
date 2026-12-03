# Keys and keypad

A keypad is made of keys plus the background around them. The background shows
each key's shift possibilities.

The HP 42 is used as the working example below. Examples are non-normative.

## Key functions

A key can carry several functions, one for each shift state:

| Function | Where its legend appears |
|---|---|
| Main | On the key face (the key label) |
| Shift | Above or below the key |
| Magenta shift | In the background above the key, left-justified |
| Cyan shift | In the background above the key, right-justified |
| Bottom | In the background, centered under the key |
| Numeric | Digit entry, for example `0`–`9` |
| Alpha | Usually at the bottom right of the key |

Sometimes a key has only one top shift: a single magenta function and no cyan
function. In that case the magenta legend is centered instead of
left-justified.

Entry functions append to the X register: typing a digit appends the digit,
and the alpha function appends its letter.

## Shift states

Working names for the key states: **unshifted**, **shifted**, **magenta
shifted**, **cyan shifted**, **bottom shifted**, and **alpha shifted**. More
shift states, such as softkey sets, will be described later.

- **The whole keypad shifts.** Selecting a shift moves every key into that
  shift state, not just one key.
- **Key labels change.** On a physical calculator the shifted function is
  printed beside the key. In multiCalc, the key label itself changes to show
  the function for the current shift state.
- **One-shot shifts** (shift, magenta, cyan, bottom) revert to unshifted after
  any key press. Example: `COS` becomes `HCOS` when shifted magenta; pressing
  it runs `HCOS`, and the keypad returns to unshifted.
- **Sticky shifts** (alpha and softkey sets) stay on until turned off. With
  alpha on, keys stay `A`–`Z` until alpha is turned off.
- **Shifts can always be changed.** Any shift can be turned on or off, or
  replaced by another, for example after selecting the wrong one.

The only difference between a one-shot shift and a sticky shift is whether it
stays on after a key press. Both change the key labels.

## Softkeys

On the HP 42, only the top row has softkeys. Those keys switch between sets of
functions (for example hyperbolic, hexadecimal, integer, alphabetic, and
memory), and each set stays on until the keypad returns to normal.

In multiCalc there is no technical reason for softkeys to be limited to the
top row: any key could be a softkey. That is likely too confusing for now.

## Key shapes and layout

- **Widths vary.** For example, on an HP the `9` key is single width and the
  `ENTER` key is double width.
- **Rows vary.** Rows can hold different numbers of keys (for example 3, 4,
  or 5), spread evenly across the row.
- **Heights can vary.** A key may be more than one row high as well as more
  than one column wide.
- **Irregular shapes later.** An L-shaped key (double width at one end, single
  at the other) is possible in theory but is not a first requirement.

## Device notes

The two colored top shifts, left- and right-justified, with alpha letters at
the lower right, match the HP 48G series: purple left-shift legends above left,
green right-shift legends above right, and white alpha letters at the lower
right. Pressing alpha once applies it to one key; pressing it twice locks it
([HP 48G/GX Pocket Guide](https://archive.org/stream/the-hp-48g-48gx-pocket-guide/The%20HP%2048G%2048GX%20Pocket%20Guide_djvu.txt),
[HP 48GX data](https://www.finseth.com/hpdata/hp48gx.php)).

The HP-42S itself has a single orange shift, with shifted functions printed
above the keys. It has no letters on the keyboard: characters are typed
through the ALPHA menu on the top-row softkeys, into a separate ALPHA register
([HP-42S Owner's Manual](https://archive.org/stream/hp-42s-owners-manual/HP-42s-Owners-Manual_djvu.txt)).

## Shift decisions

- **Combining** ([#47](https://github.com/tyohDeveloper/multiCalc/issues/47)): at most one sticky shift and one one-shot
  shift can be active together. A one-shot shift applies on top of a sticky
  shift for one key press, for example alpha plus magenta for a lowercase
  letter. Two one-shot shifts never combine: selecting a second one replaces
  the first. Each combination is a named state in a key's data (for example,
  `alpha+magenta`); a key that doesn't define it has no function in that
  state.
- **No function in a state** ([#49](https://github.com/tyohDeveloper/multiCalc/issues/49)): the key is blank and visibly
  disabled. Pressing it does nothing except clear a one-shot shift, consistent
  with one-shot shifts reverting after any key press. It never falls back to
  the unshifted function.
- **Showing the state** ([#50](https://github.com/tyohDeveloper/multiCalc/issues/50)): three signals together, so color is
  never the only one: the changed key labels, an indicator in the display area
  naming the shift (for example, `MAG` or `α`), and a keypad tint as a
  secondary cue. Shift changes are announced to screen readers.
- **Persistence** ([#51](https://github.com/tyohDeveloper/multiCalc/issues/51)): whether a shift is one-shot or sticky is a
  property of each shift in the calculator's data. Pressing an active shift's
  key turns it off. Selecting a different shift of the same kind replaces it.
  A one-shot shift selected while a sticky shift is on applies for one key,
  then the sticky shift resumes. HP 48-style alpha (once for one key, twice to
  lock) may be added later as a device-specific option.
- **Bottom function** ([#48](https://github.com/tyohDeveloper/multiCalc/issues/48)): an ordinary shift state whose legend is
  centered under the key. It has its own shift key, is one-shot by default,
  and follows all the other shift decisions. Device precedent: the HP 12C's
  blue `g` functions, printed on the lower face of each key
  ([HP 12C user's guide](https://literature.hpcalc.org/official/hp12c-ug-en.pdf)).
- **Numeric function** ([#48](https://github.com/tyohDeveloper/multiCalc/issues/48)): the character a key adds to the X
  register during number entry: `0`–`9`, the decimal point, exponent entry,
  and `A`–`F` in hexadecimal. It is not a shift state. It is kept separate
  from the main function so a key can enter a digit in one number base and run
  a function otherwise. For the `0`–`9` keys it is usually the same as the
  main function. Digits that aren't valid in the current base (for example,
  `8` and `9` in octal) are blank and disabled, like any key with no function
  ([#49](https://github.com/tyohDeveloper/multiCalc/issues/49)).

## Open questions

- Does alpha always append to the X register, or can a calculator use a
  separate alpha register, as on the HP-42S? ([#52](https://github.com/tyohDeveloper/multiCalc/issues/52))
- How are key shapes and positions described in data, and what is the
  minimum touch size for a key? ([#53](https://github.com/tyohDeveloper/multiCalc/issues/53))

[Home](Home.md)
