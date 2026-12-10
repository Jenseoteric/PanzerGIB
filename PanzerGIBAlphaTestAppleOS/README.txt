PanzerGIB - alpha playtest (Mac)
================================

A small multiplayer first-person tank arena shooter. One hit kills. Shells
bounce three times and explode on the fourth hit. The barrel blast throws
your tank around. Up to 8 players, and Mac and Windows players can play in
the same match (everyone needs the same version of the game).

Thanks for playtesting! This is an early build: expect rough edges.


Starting
--------
Needs macOS 11 (Big Sur) or newer, on an Apple Silicon or Intel Mac.

1. Move PanzerGIB.app to your Applications folder (or anywhere you like).
2. The first time: Control-click (or right-click) PanzerGIB.app and choose
   Open, then Open again. The game is not signed by Apple, so a normal
   double-click is refused the first time.
   If macOS still refuses ("cannot be opened" / "is damaged"): open
   System Settings -> Privacy & Security, scroll down and click
   "Open Anyway". Or run this in Terminal:
       xattr -dr com.apple.quarantine /Applications/PanzerGIB.app
3. After that, open it normally.

A mouse is strongly recommended. On a trackpad, right click = click with two
fingers.


Controls (all keys can be changed in Settings)
--------
  W / S          drive forward / reverse
  A / D          turn the hull (on the ground and in the air)
  Mouse          aim (the turret follows your view)
  Left click     fire a shell (hold to keep firing)
  Right click    barrel blast: pushes your tank away from whatever is in
                 front of the barrel; never hurts anyone
  Space          jump
  Tab            scoreboard
  Left Shift     zoom (hold)
  Esc            pause menu (the match keeps running)

The round compass at the bottom of the screen shows where your hull points
compared to where you are looking.

Controller (Xbox, PlayStation, Switch Pro and most others; plug it in at
any time, before or during a game):
  Left stick     drive and turn the hull (push half way = half speed)
  Right stick    aim
  RT / LT        fire a shell / barrel blast
  A (Cross)      jump
  RB             zoom (hold)
  Back / View    scoreboard
  Start          pause menu
In menus a stick moves the pointer, A clicks and B goes back; LB / RB
switch the tabs in Settings. Settings -> Controls has a keyboard / mouse
column and a controller column: click a binding and press the new button
(Delete clears it, Esc or Start cancels). Look speed, dead zone, invert,
swap sticks and rumble are on the same page.

Moving fast: in the air, hold W and turn the hull with A or D to gain speed.
Press Space again right as you land (within a split second) to keep that
speed and jump again: bunny-hopping. There is no top speed.

Other tricks: bank shells off walls around corners. Look straight down and
blast to fly (two blasts in a row go higher).

Scoring: +1 per kill, -1 for killing yourself. Kills with a shell that
bounced two or three times show up in purple.

Hot Potato (pick it as the mode in the lobby): nobody has live rounds.
One tank has the hot potato (the big spinning potato over it) and only it
can fire: little potatoes that bounce like shells but hurt nobody. Hit
someone with one and the potato is theirs. After 60 s the potato blows up
whoever holds it: they are out, and a new potato goes to someone else.
Nobody respawns (falling into the water or the void puts you out too).
The last tank standing wins.

Jousting (the third mode): no shells - your barrel is a lance, a bit
longer and with a sharp point, and any tank it touches is destroyed. It
points where you look. If two tanks run each other through at the same
moment, the faster one survives. The blast (right mouse) still works:
use it to launch yourself at someone.

Elimination (the fourth mode): rounds, and nobody respawns. The last
tank standing wins the round and gets a point. After a second of
scores, the next round starts on a random different map: everyone waits,
frozen, for "1.. GO!", then it is on. The match time is for the whole
match; the highest score at the end wins.

If you drop out of a match (lost connection, crash), join the same
server again before the match ends: you get your score back.

Map5 is an island in the sea: driving into the water sinks your tank.
The steep ramp along the north shore is a surf ramp - you slide along it
instead of driving up it.

Map6 (Foundry) has a lava pit (touching the lava destroys your tank), jump
pads that throw you across the map, speed strips, and teleport booths in
two corners: drive in and you come out on the other side of the map.

fogofwar is a drowned forest in thick fog: you see 20-30 m, no more.
Three paths on each side (a thicket with a hollow log and a treehouse,
a road of fallen trees, a bog of causeways), a great tree with a
tunnel through it in the middle, and two rotten bridges. The dark bog
pools are deadly: drive in and your tank sinks.

Tanks coast when you let go of the throttle, the more the faster they
go: from full speed they roll about 4 m, after a jump pad or a bunny-hop
chain much further. Press reverse to brake hard.

Slow computer? Settings -> Graphics -> Lighting: turn Shadows down
first. Dynamic lights matter less. (The fog has no setting: it belongs
to the maps that have it.)

Your tank picture: Settings -> Tank picture -> Choose... and pick a PNG,
JPG or GIF (up to 4 MB; an animated GIF loops on the tank). The line
below says whether it was accepted, and if not, why. Everyone in the
server sees it on your tank's hull and turret; nobody keeps a copy after
you leave. Remove takes it off.


Playing together (Mac and Windows mixed is fine)
----------------
One player hosts, the others join. Nobody ever needs to share an IP
address: only join codes, and a code does not show the address.

Host:  Host Server -> name it -> Create. Pick the mode, map and time limit, then
       Start. The lobby shows two join codes (Copy puts one on the
       clipboard):
         Internet code  - send this to players anywhere
         Same network   - for players on your own Wi-Fi
Join:  Join Server -> type the join code, or click the game if it is listed
       under "Games on your network".

Over the internet (two codes, nothing to install):
  1. The host sends the Internet code. The joiner types it in.
  2. The joiner's screen shows an ANSWER CODE: they Copy it and send it
     back to the host (keep that window open).
  3. The host pastes it under "Answer code" in the lobby and clicks Let in.
     Both games then "punch" through their routers and the joiner arrives,
     usually within a few seconds.
If the host's router already forwards the port, step 2-3 are not needed:
the joiner gets straight in.

This works with most home routers. It does not work on some mobile
networks and with a few routers; then use Tailscale (below).

The first time you host, macOS may ask whether PanzerGIB may accept
incoming network connections, and whether it may find devices on your
local network: click Allow both times. If you clicked Don't Allow, turn
PanzerGIB on in System Settings -> Privacy & Security -> Local Network
(without it the game cannot reach your router: "No answer from the
router").

Note: the host cannot test the internet code from their own house (most
home routers do not loop it back); it works for people elsewhere.


If the internet code does not work: Tailscale
---------------------------------------------
If "Let in" says "No answer from them" after a minute, the routers do not
allow hole punching. Tailscale (free, for Windows and Mac)
links your computers directly, so the routers no longer matter:

1. Everyone installs Tailscale from tailscale.com/download and signs in.
2. The host invites the others to their tailnet: in the Tailscale admin
   page (login.tailscale.com) -> Users -> Invite users (or Share a single
   machine). Each player accepts the invite.
3. Start the game after Tailscale shows "Connected". The host's lobby now
   shows a third code, "Tailscale": send that one. Joiners type it into
   Join Server as usual.


Reporting problems
------------------
Settings and the log are in ~/Library/Application Support/PanzerGIB/
(in Finder: Go -> Go to Folder..., paste that path). Please send:
  - what happened and what you were doing,
  - tankgib.log from that folder (it is rewritten every time the game
    starts, so copy it before starting again).

Delete settings.cfg there to go back to the default settings.
