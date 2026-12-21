# Steam Input

MS2Godot has no Steam build and does not use the Steamworks SDK. You can still play it through Steam with Steam Input:
add it as a non-Steam game, and Steam translates your controller (a Steam Deck, a Steam Controller, a PlayStation or
Switch pad, a pad with back paddles) into a virtual Xbox pad. The game reads that like any other Xbox pad, so the game's
own pad bindings, the button prompts and the radial menu all work unchanged.

## Turn the pad on in the game

The game pad is off by default, as in the original client. Open the game options, go to the game pad page and turn the
game pad on. The game pad page is shown when the client data has the game pad feature. *Reset* on a key binding page
restores the default pad layout listed below.

The button art follows **Options > Interface > Movement > Game pad button prompts**. *Original*, the default, draws the
client's own art. *Auto* picks the art from the pad the game sees. Through Steam Input that is Steam's virtual Xbox pad, so *Auto* shows Xbox buttons. Pick *Steam Deck*,
*PlayStation* or another style there if you want the art to match the controller in your hands.

## Add MS2Godot to Steam

1. In the Steam desktop client, choose **Games > Add a Non-Steam Game to My Library...**.
2. Choose **Browse...** and select the game: `MS2Godot.exe` on Windows, `MS2Godot.x86_64` on Linux. Then choose
   **Add Selected Programs**.
3. Start the game from your Steam library. Steam Input only applies when Steam starts the game.

On a Steam Deck, add it in desktop mode the same way, then switch back to game mode. The game shows up under
**Non-Steam** in the library.

## Turn Steam Input on for it

1. In the library, right-click MS2Godot and choose **Properties... > Controller**.
2. Set the override to **Enable Steam Input**.

On a Steam Deck the built-in controls always go through Steam Input, so there is nothing to change there.

## A sample layout

Start from Steam's **Gamepad** template. It sends every button as the same Xbox button, so the game's default pad
layout works as it is. Then use the extra buttons a controller has (the Steam Deck's L4, L5, R4 and R5, the Steam
Controller's grips, a pad's back paddles) for quick slots and the radial menu.

### The game's default pad chords

Quick slots 1 to 22 sit on a held trigger or bumper plus a button. The slot numbers are the ones on the quick slot bar.

| Held | D-pad left | D-pad up | D-pad right | D-pad down | X | Y | B | A |
|---|---|---|---|---|---|---|---|---|
| Left trigger | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| Right trigger | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 |
| Left bumper | | 17 | | 20 | 21 | 18 | 19 | 22 |

While a trigger or bumper is held, the quick slot bar shows which slots its buttons reach. A chord counts when the
trigger or bumper is held and the button is pressed in the same frame or later. So a single Steam Input button that
sends both at once uses the slot in one press.

### Back buttons

In the layout editor, pick a back button, choose the first command, then add the second one with **Add extra command**.
For example:

| Button | Commands | What it does |
|---|---|---|
| R4 | Left stick click | Hold for the radial menu (see below), let go to use the entry |
| L4 | Left trigger (full pull) + D-pad left | Quick slot 1 |
| L5 | Left trigger (full pull) + D-pad up | Quick slot 2 |
| R5 | Right trigger (full pull) + D-pad left | Quick slot 9 |

Any other slot from the table above works the same way. Keep the extra command on the same button, not on a mode
shift. A chord needs both parts in the same press.

## The radial menu

Holding the left stick click in the field opens a radial menu. Through Steam Input, a back button set to *Left stick
click* does the same.

- The **right stick** points at one of up to eight entries. **D-pad left and right** turn the pages.
- **Letting go** uses the entry pointed at. Letting go with nothing pointed at, or pressing the pad's cancel button,
  closes it without a use.
- The pages are:
  - **Quick slots** past the first bar: slots 9 to 22 that hold something. A slot you bound to a plain pad button is
    left out, since it is already one press away. Slots 1 to 8 are the first bar on the left trigger.
  - **Emotes**: your emotes, favourites first.
  - **Mount and pet calls**: one per mount and pet item in your bag.
- While it is open, the right stick and the d-pad sides only work the menu. The left stick still walks.
- It closes on its own on a teleport, a map change, death or revival, mounting or dismounting, a camera mode change,
  the pad cursor mode, a window that takes the input, or when the game loses focus.
- With text-to-speech notices on, it reads the page name and each entry you point at.
- It is on by default: **Options > Interface > Movement > Pad radial menu**. It stays shut if you bound the left stick
  click to an action yourself, or while the pad cursor mode is on (there the left stick click is the left mouse button).

## Using the game's own bindings instead

If you would rather bind the pad in the game's key binding pages and not in Steam, turn Steam Input off for MS2Godot.
Right-click it in the library, choose **Properties... > Controller**, and set the override to **Disable Steam Input**.
The game then reads the controller directly. It knows Xbox, PlayStation, Switch, Steam Deck and Steam Controller pads,
and *Auto* prompts follow the pad it sees.

If the game sees both the real pad and Steam's virtual one, it reads the one you pressed last.
