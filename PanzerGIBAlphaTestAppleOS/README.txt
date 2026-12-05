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
  Esc            pause menu (the match keeps running)

The round compass at the bottom of the screen shows where your hull points
compared to where you are looking.

Moving fast: in the air, hold W and turn the hull with A or D to gain speed.
Press Space again right as you land (within a split second) to keep that
speed and jump again: bunny-hopping. There is no top speed.

Other tricks: bank shells off walls around corners. Look straight down and
blast to fly (two blasts in a row go higher).

Scoring: +1 per kill, -1 for killing yourself.


Playing together (Mac and Windows mixed is fine)
----------------
One player hosts, the others join.

Host:  Host Server -> name it -> Create. Pick the map and time limit, then
       Start. The lobby shows a join code (Copy puts it on the clipboard).
Join:  Join Server -> type the join code, or click the game if it is listed
       under "Games on your network".

If you host and macOS asks whether PanzerGIB may accept incoming network
connections, click Allow.

Same house / same network: the join code just works.

Over the internet: the join code only works on the host's own network. The
host must forward UDP port 26000 on their router to their computer; the
others then join with the host's public IP address (for example 1.2.3.4).


Reporting problems
------------------
Settings and the log are in ~/Library/Application Support/PanzerGIB/
(in Finder: Go -> Go to Folder..., paste that path). Please send:
  - what happened and what you were doing,
  - tankgib.log from that folder (it is rewritten every time the game
    starts, so copy it before starting again).

Delete settings.cfg there to go back to the default settings.
