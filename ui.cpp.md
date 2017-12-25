`ui.cpp` contains all functions related to drawing graphics, or in general anything to do with **U**ser **I**nterface

`InitializeScreens()`, `setPixel()`, `ClearScreen()`, `DrawRectangle()`, `DrawCharacter()`, and `DrawString()` are all self-explanatory, so, let's move on to the interesting stuff

`DrawHeader(u16* screen, const char *str, int offset)`
---
Clears the screen, draws a blue rectangle at top, then draws in white characters the string you give it. `offset` is the offset in pixels, so that your string printout is centered

`DrawInfo(int loglevel)`
---
This draws the grey rectangle at the bottom which shows you the flashcart_core version and the ntrboot_flasher_nds version.
This also prints out the current log level setting via `loglevel`

---
`DrawStringF()` and `ShowProgress()` are taken from ntrboot_flasher, so there isn't much to explain here