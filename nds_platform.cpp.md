`nds_platform.cpp` is where the actual dumping, injecting, file I/O, and logging is done. It's where the mandatory flashcart_core functions are defined via reopening their namespaces and slotting them in. And it's also just 160 lines, pretty straightforward.

First up, we reopen up the flashcart_core::platform namespace to define `showProgress()`, `logMessage()` and `getBlowfishKey()`, the 3 functions that you need to define in order to make flashcart_core work. 

`logMessage()`
---
The way this function works is that you give it an [enum](https://github.com/ntrteam/flashcart_core/blob/master/platform.h#L6) for the log type (the string that will be printed in the brackets at the start of every line, `[INFO]` for example), the string to print to the log file, and then any other string that you give it via the formatting, like you do with `printf()` where you can give it as many arguments as you want. Then it will write all that to the log file, and it will break a new line. 

This function is implemented pretty much in the same way as it is in ntrboot_flasher, by using `sprintf()` and `vprintf()`. The only limitation is that the string to print is stored in a 100 character array. Right now, we hope that no one decides to write to the log something that is bigger than 100 characters. This is something that must be fixed in the future.

`showProgress()`
---
This is *identical* to the one from ntrboot_flasher, as shown [here](https://github.com/jason0597/ntrboot_flasher_nds/blob/master/source/ui.cpp#L133). 

`getBlowfishKey()`
---
Just returns the blowfish keys. I just shoved all 3 blowfish keys in `binaries.h`, and I pull them from there and put them in the returns.    
[Here's what I used to extract the `.bin`s to hex arrays](https://github.com/jason0597/A9K11AIO/tree/master/bin2text)

`DumpFlash()`
---
This is a straightforward function
1. We mount the fat partition
1. mkdir the ntrboot folder
1. unmount fat

Then, we go through this loop where we dump the flash every half a megabyte. We first allocate a 0x80000 array to store the half megabyte, and then:
1. If it's the first iteration, we start at 0. Else, we append the bytes to the previous write
1. Read flash into array
1. `fopen()` backup.bin
1. Write to backup.bin
1. Close the file, unmount fat, and re-iterate the loop

Once the loop is finished, we delete the array, and we exit the function.
There's also this return mechanism which returns an error code if something goes wrong. This is because the actual error handling has to happen in `menu.cpp`, not `nds_platform.cpp`, and so we have this mechanism which will return a value that is later handled by `menu_lvl2()`. Also note that `return;` will end the function right there, so we have to delete any arrays/close any files before we end the function with a return code.

`InjectFIRM()`
---
This is another function which is very straightforward.
First, we try to mount fat; if it fails, we return and it ends here.

Then, we try to open the `.firm` file. If this fails, we return an error code. If it succeeds we try reading the file, then we close the file, unmount fat, and call `injectNtrBoot()`.
Once injection is finished, we delete the array we made and return an ALL_OK.

---
An important thing to note here is that the internal functions of flashcart_core manage the printouts for us. This means that if you call e.g. `injectNtrBoot()`, the program will not just freeze there waiting for the operation to fininsh. flashcart_core will take care of the printouts mid-flashing so that the program reports back that it's doing some work.
