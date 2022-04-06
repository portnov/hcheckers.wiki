Welcome to the hcheckers wiki!

# Architecture

HCheckers has client-server architecture. The server (`hcheckersd`) works as a game server, allowing several game sessions to happen at the same time. Client application (`hcheckersc.py`) displays the board and lets the user interact with the server. From user's perspective, the client application is the program itself. But in fact, all "interesting things", such as game rules and AI, are in the server, and client application is merely an interface.

# HCheckers client application

## Main window

![Screenshot_20220405_204205](https://user-images.githubusercontent.com/284644/161792729-86179cc3-974f-4311-9136-1350f1bb8299.png)

The main window contains the following parts:

* Menu bar. The menus are described at the [Menus](https://github.com/portnov/hcheckers/wiki/Menus) page.
* Toolbar. Commands in the toolbar repeat the most used commands from the menu.
* The area with a message from another side (another player) - at left, under the toolbar. This, for example, shows the last move of another player, or whether another player has accepted your draw offer.
* The widget with pieces counts. This shows how many are men and kings of each color currently on the board.
* The main area with the board.
* Optional [History](https://github.com/portnov/hcheckers/wiki/History) docker. By default it is not shown.
* Optional Log docker.
* Status bar. It shows current game status, used game rules, and the name of used AI preset (if any).

# HCheckers Server application

HCheckers server can be run with `hcheckersd` command. 