So now that we went through all of the program's code, the fitting thing to do for a finish is to explain *how it's all brought together*.

Here's a basic image of what the program's structure boils down to:
![img](https://i.imgur.com/7GCV4r4.png)

The short version of it is this:

1. `main()` is called
1. `main()` calls `menu_lvl1()` after doing preliminary things (print boot message, init screens, etc.)
1. `menu_lvl1()` begins its procedure. It sets up the headers for both screens and enters its while loop
1. Once the user has made a selection, `menu_lvl1()` calls `menu_lvl2()` (and passes the appropriate variables)
1. `menu_lvl2()` begins its procedure. It setups up the top screen and enters its while loop
1. Once the user has made a selection, `menu_lvl2()` prompts the user with a button combination.
1. Once that is done, it goes into the appropriate function `DumpFlash()` or `InjectFIRM()`
1. Once the function that was called finishes, a return code gets returned
1. `menu_lvl2()` uses the return code to print out an appropriate message for the error code that was received
1. Once the message has been accepted (`WaitKey()` was called to wait for the user to read), it returns back to `menu_lvl1()`

And the cycle repeats!
...if you want it of course. Normally what you'd do is shut down your 3DS after you finished injecting your flashcart.