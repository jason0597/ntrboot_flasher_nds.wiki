`menu.cpp` is probably the most important file for the entire program. It's from where everything is called, and it's also where the main loops are at (for the UIs).

Let's go through the functions one by one to see what they do:

`void print_boot_msg(void)`
--- 
Will print out the red and scary boot message that tells noobs what to do if they are lost. It also contains the necessary code that checks for button presses and exits or continues depending on what button was pressed.

`void WaitPress(u32 KEY)` 
---
Give it a key, and it will enter a while loop and wait for that key to be pressed. Pretty simple.

`void menu_lvl1(Flashcart* cart, bool isDevMode)` 
---
This is where the **main** loop is located at (*main* meaning the menu from which you select your flashcart, the first menu that you see upon booting up the program)

It declares a new variable which will hold the menu selection that the user has selected with their dpad, which flashcart they have chosen. After that it calls `DrawHeader()` twice, and then `DrawInfo()` (the fact that their order is a bit mixed up is not accidental, `DrawHeader()` clears the screen it is given every time you call it, so, we first draw the top screen header, then call `DrawInfo()` (which doesn't clear the screen), and then we call `DrawHeader()` again for the bottom screen).
Next, it prints out all the flashcart information on the bottom screen with the help of `DrawStringF()`, and after that, we are off to the main loop.

The way in which the main loop works is that you have this variable, `reprintFlag`, and it's there to signal whether or not to reprint the bottom screen with the flashcart information. The reason why we are so conservative with this is because drawing flashcart information on the bottom screen causes noticeable flickering, and we only want to reprint the flashcart information every time the user has actually selected a new flashcart, not every time the loop re-iterates.
 
Now, `reprintFlag` has been set to `false`, and we start going through the loop procedure. The first thing we do is print out all the flashcarts that you can select with a simple for loop that breaks a new line every time it prints a flashcart name. We don't hardcode this, we just do `flashcart_list->size()` and we know how many flashcarts there are (this also doubles as a way to make it so that it can easily be updated with a new flashcart_core release). We also utilize a ternary operator to determine whether the current printout should either be white (for a non selected flashcart), or red (for a selected flashcart), by doing `(i == menu_sel) ?` for the current iteration of the for loop.

You can press any of **4** buttons; KEY_UP, KEY_DOWN, KEY_Y, and KEY_A. Up and down select a new flashcart, and when you select a new flashcart it sets the `reprintFlag` to `true` so that it signals the if statement at the end of our loop to reprint the bottom screen information because the current selection was just changed. The Y key changes the loglevel for `ntrboot.log`, just like it does in the `.firm` flasher. 

The reason why `global_loglevel` is named `global` is because it is actually a global variable declared as `extern` in `ui.h`. I chose `ui.h` because it happened to be a header file that was included by both `menu.cpp` (from where you actually change the loglevel), and `nds_platform.cpp` (where it's actually needed by flashcart_core's `logMessage()`)

Once the user presses the A key, `if (keysDown() & KEY_A)` succeeds and then it proceeds to init the card via `card.state(NTRState::Key2)` and `cart->initialize(&card)`. We of course have an if statement to determine whether the card init was sucessful or not, and if it wasn't, then the program would inform the user that flashcart setup failed, wait for them to press B, and then break out of whatever if statements we were in, to the closing bracket of the while loop so that we start re-iterating the while loop. If however flashcart setup *was* sucessful, then we execute `menu_lvl2()`.

`void menu_lvl2(Flashcart* cart, bool isDevMode)`
---
This may seem like a very big function but it's actually quite simple. 

We first redraw the top screen header because now we want it to show the flashcart's name, not a generic "Select your flashcart" message. In the process of redrawing the header, we also clear the top screen. We don't clear the bottom screen because it's nice to still have the flashcart information available.

After that, we get into the main loop, and we start off with a `bool breakCondition = false` and a `while (!breakCondition)`. The reason for this is because we want to be able to break out of the while loop from inside a case statement, where typing `break;` would just break out of the case, not the parent loop.

Next, we `DrawString()` our top screen strings, we scan the keys, and we start going through our options.

Pressing down goes down the selection, pressing up goes up the selection, and pressing B breaks out of the loop and goes back to the main `menu_lvl1()` menu.

After this, we go into where the magic happens, when you press A on an option. It first asks you to enter the button combination to proceed, and we do that with `d0k3_buttoncombo()`. I won't go into details on how this works, as it's not written in a clean matter (and there is still room for improvement!), but suffice it to say, *it works*. You can look at it yourself.

After that, there are a whole bunch of cases that we choose from, and it all depends on what return we get from `InjectFIRM()` or `DumpFlash()`. 
To find out more, let's dig into `nds_platform.cpp`, where the **real** magic happens

[nds_platform.cpp](https://github.com/jason0597/ntrboot_flasher_nds/wiki/nds_platform.cpp)
