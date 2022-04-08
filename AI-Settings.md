HCheckers allows for detailed tuning of AI parameters, so the user can not only select between "fast" and "strong" AI, but also configure different tendencies.

AI used by HCheckers is based on [alpha-beta pruning](https://en.wikipedia.org/wiki/Alpha%E2%80%93beta_pruning), with some optimizations.
The AI looks through the tree of possible moves for a certain depth by default. For some "interesting" branches of the tree (for example, for sequences of captures), it looks deeper. If there are too many possible moves at first level, AI can reduce the depth, to save time. If there are, on the contrary, too few possible moves, it can think deeper. If AI thinks it is loosing the game, it can optionally increase thinking depth.

All parameters defining "thinking depth" are configured in "half-steps". One step is one move of two players, and half-step is one move of one player.

AI settings are configured in the [Settings](https://github.com/portnov/hcheckers/wiki/Preferences) dialog. Different sets of settings are stored as named presets. The user can select AI preset to play with in the ["new game"](https://github.com/portnov/hcheckers/wiki/New-Game) dialog.

AI preset editor under **AI Presets** tab of the Settings dialog consists of several tabs.

## General tab

* **Title**. The name of preset. Mandatory parameter.
* **Default depth (half-steps)**. Default depth of thinking.
* **Minimum depth**. Depth of thinking which is applied when there are too many possible moves.
* **Forced mode depth**. Additional depth to apply in "forced mode", i.e. when there is only one possible move, which is a capture, enforced by checkers rules. If after `Default depth` of half-steps AI sees that there is a single possible "forced" move, it continues to think for another `forced mode depth` half steps maximum (it stops if sequence of captures ends).
* **Static search mode threshold**
* **Think better if situation seem bad**. If checked, the AI will increase thinking depth for one step, if it thinks it is loosing the game.
* **`Few moves' mode bound**. If the number of possible moves is less than the number specified here, the AI will increase thinking depth.
* **`Too many moves' mode bound**. If the number of possible moves is greater than the number specified here, the AI will reduce thinking depth.
* **Use positional score**. If checked, then to understand in whose favor is current situation on the board, AI will consider not only the number of pieces on the board, but also their positions. This increases AI strength a lot, as well as thinking time.
* **Continue thinking while there is time**. If checked, AI will try to think deeper and deeper, within specified timeout.
* **Timeout (seconds)**. Maximum time for AI to think. This is available only when **continue thinking while there is time** is enabled.
* **Random opening depth**. AI will consider first N moves in each game as opening, and within this opening, it will select not exactly best move, but instead it will randomly select one of M (specified in the next parameter) best moves. This random behaviour makes AI game less strong, but more "human" and "diverse".
* **Random opening options**. Number of best moves, to select from in the opening. To disable random behaviour, set this to 1.
* **Accept draws**. This defines how should the AI react if you offer it a draw. The available options are:
  * Always accept
  * Always decline
  * Accept if AI is loosing