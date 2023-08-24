# What is Vim?
* Vim is an advanced text editor.
* Vim = Vi + IMproved
* Vi is short for visual
* Vi has been replaced by Vim

# Modes
* Insert 
* Command/Normal
* Line
* there are more

# Start/Stop Vim
Open terminal and type `vim`. It starts in normal mode.
To exit, we need to enter to press ESC to enter command line mode and then `:q!`.

# Vim create file
`vim <file_name>`. By default we are in normal mode, to enter in insert mode press `i`/insert.

To save the changes ESC to enter command line `:wq`.

# Navigation in Normal mode
* To move down a line, press `j`.
* To move up a line, press `k`.
* To move to the right, press `l`.
* To move to the left, press `h`.
* `Ctrl+f` is the same as the "page down" operation.
* `Ctrl+b` is the same as the "page up" operation.
* To move forward by word, use `w`.
* To move forward by end of the word, use `e`.
* To move backward by word, use `b`.
* To go to the beginning of the file, type `1gg` or just `gg`.
* To move to the last line of the file, type `$G` or just `G`.
* To go to a specific line number use `<LINE_NUMBER>gg` or `<LINE_NUMBER>G`.  For example, to go to line 27, type 27gg or 27G.
* You can even use line mode to go to a specific line.  For example, to move to line 32, you would type `:32<ENTER>`.  To go to the last line, use `:$<ENTER>`.
* `^/0` move to the beginning of the line
* `$` move to the end of the line
* `z+Enter` position text based on the caret location
* `CTRL+g` shows the current position of the caret in the file
![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/ff8e2a79-aaa7-4c0e-8b10-74f3f05fed2c)

* `g+CTRL+g` gives more information
![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/3842b698-03a3-4e5b-a486-5d96592721bf)

* enable ruler `:set ruler` will show row,column
![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/f98978da-1e2c-4ba9-8b26-8756d38afe5b)

* To disable it `:set noruler`
* the ruler can be toggled with `:set ruler!`

# Deleting text
* `x`/`dl` delete the char at the caret position
* `X`/`dh` deletes the char before the caret
* `dw` delete word - depends on where the position is
* `dj` delete the current line and the line below it
* `dk` delete the current line and the line above it
* `d0` delete everything from 0 position in the line to the caret
* `d$`/`D` delete everything from caret position in the line to the end of the line
* `dd` delete the current line
* `2dd` delete 2 lines
* `d3w` delete 3 words
* `2d3w` delete 3 words 2 times
* `[count]operation[count]{motion}`
* `.` repeats the last operation
* `:w` save file

# Help
Open a file and type `:help` or `:help <command>` for example `:help dd`

* `Ctrl+o` go to the previous section (backward)
* `Ctrl+i` go to the next section (forward)
* `Ctrl+]` navigate to a keyword - first position, the caret to the keyword
* `Ctrl+d` list the commands that match the command before the caret, for example if we have `:h :q` it will bring all possible commands
![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/76e0c282-c153-414f-8431-9629eb032898)
* `Tab`/`shift+tab` will cycle through the available options for autocompletion

# Copy/Paste
* cut with a line with `dd` then paste after the current line with `p` or above the current line with `P`
* cut a letter with `x` the paste with `p` after the caret and `P` before the caret
* `y` yanking(copy) `yw` copy word, `2yw` copy 2 words
* `yy` copy line
* `u` undo
* `ctrl+r` redo

# Register types
* Unnamed - currently shown above copy/paste - ""
"" Holds text from d,c,s,x and operations
* Numbered - "0 ... "9
"0 holds last text yanked (y)
"1 holds last text deleted (d) or changed (c)
Numbered registers shift with each d or c.
* Named - 26 with index from "a to "z

`:reg` - we see the register of deleted and copied operations. To specify which entry to paste we use `"<numbered_index>p` or `"<numbered_index>P`

`"_dd` black hole register - nothing change in the register

`"ayy"` copy the current line to the "a register
`"Ayy` append the "a register

`[count][register]operator` or `[register][count]operator`
`2"ap` or `"a2p` paste the current register 2 times

# Insert Mode
* `i`/`insert` to edit the text.
* `I`/`^i` to start editing at the first not blank character of the line.
* `a` to append text after current caret position.
* `A` to append the end of the line.
* `o` adds a new line below
* `O` adds a new line above
* `<count>a` + `<text>` + `ESC` add count text/char on the same one
* `<count>o` + `<text>` + `ESC` repeat text on multiple lines
* `R` replace text
* `r` replace character
* `cw` + `new text` change word
* `"acw` using the named register
* `c$`/`C` change everything after the caret
* `[lines_count]cc` replace the whole line
* `~` toggle the letter case 
* `g~`+`Enter`/`g~$`/g~~ toggle the case for the whole line
* `g~[count]w` toggle the current word
* `gUw` for a word to be upercase
* `guw` for a word to be lowercase
* `gU[count]U`/`gu[count]u` change the case for the whole line
* `[count]J` combines 2 lines by adding empty space between the two
* `f<char>` find next char in the current line
* `F<char>` find previous char in the current line
* `;` repeats the find command `fa`, `;` will be `fa` 
* `,` repeats the find but in the opposite direction
* `t<char>` find a char but position one char before
* `T<char>` find a char but position one char after
* `/` find next in the document, `n` for next, `N` previous
* `?` find previous in the document, `n` for previous, `N` next

Enable `is`, it is not enabled, use `set is?` to check. In response, `incsearch` should be returned. To enable it `set is`. To disable `set nois` - response `noincsearch`

Highlights are removed with `:nohls` for the current search, `:set nohls` will remove the highlighting.
* to replace words for a search use `cw` and add the new text, then move to the next, and you can use `.` to repeat the replacement.
* `*` to show the next occurrence of the word where the caret is, you can either navigate to the next with `*` or use `n/N`
* `#` to show the previous occurrence of the word where the caret is, you can either navigate to the next with `#` or use `n/N`

* `d` followed by `/<text>` will delete everything from the cursor to the text location

* `:s/<old_text>/<new_text>` text replacement for the first occurrence 
* `:s/<old_text>/<new_text>[flags]` 
* flag `g` to replace everything on the current line
* `:[range]s/<old_text>/<new_text>[flags]` range is the line that will be affected `3`, `1,4` or `%` all lines
* pattern `:[/from/],[/to/]/<old_text>/<new_text>[flags]` - `:/Local/,$s/net/org/g`
* there are different ways to escape the `/` in the search - `#` `:s#/var/pool#/usr/local#`, `\` - `:s/\/var/\/pool/\/usr/\/local#`

* `:set nu` show line numbers on the left `:set nonu`, switch `:set nu!`
![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/bb5cf186-a9ef-443f-a362-b703b91fc436)
![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/f4b4dd5e-869b-4f5c-bcc0-9c4ca7a98331)
![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/712a122d-5503-413b-93b6-8afedc5d29b4)

# Object and Macros
![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/32535b2e-3a6b-481e-97c5-0da2b13d7493)
* `daw` - delete a word
* `diw` - delete a word without the trailing whitespace - delete inner word
* `das` - delete a sentence
* `dis` - delete a sentence without the whitespaces.
* `dap`/`dip` - delete paragraph
* `ci[`/`ci]` - change everything within the brackets
* `cit` - change everything within a tag - caret is at the start of the tag <
* `cat` - change everything including the tag - caret is at the start of the tag <
* `dat` - delete everything within the tag - caret is in the tag body

## Macros
Series of operations. first position the cursor
* `qa` - to start a macro, make the changes and type `q` to save it
* `@a` - apply macro
![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/eb373e49-1ae9-449e-a7d1-9161eab26677) 

# Visual Mode
![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/de7b588a-4e58-474c-bfd1-bc9befe06ed7)
![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/a449555d-842b-446d-851f-453e2c20010a)
![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/adf2ea0f-ae8f-4cb8-b086-5c33b58d1fd1)
![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/2ac3a92d-d2c2-4ec1-8362-4d3113c31305)

# Vim settings

[Exercise-11-Vimrc.pdf](https://github.com/Tazzmanian/knowledge-base/files/12430015/Exercise-11-Vimrc.pdf)

# Buffers and Windows
`vim file_1 file_2 ...` - open multiple files

Will open the first file. To change to the other file we can use `:e file_2` with that we can open other files as well.

* `:buffers`/`:ls` to see all open files. To switch we cam use `:buffer <id>`/`:b 3`, or to next `:bn`, `:bf` to the first, `:bl` to the last.

* `Ctrl+6`/`:b#` - where 6 is ^ to switch to the previously open buffer

* `:bd <id>` - delete buffer

* `:badd file_name` - add a buffer

* `:bufdo <operation>` - do something in all buffers. `:bufdo %s/#/@/g | w` - replace and save. If we enable `hidden` we don't need to pipe the write operator but the files will be still unsaved but will be processed.

![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/55592cdb-77b7-4531-95ce-efbe982c711a)
![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/e66e842a-b60d-426c-8a52-49f53c572e55)
![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/5dafa7e5-d184-4672-9d48-7bf60876de64)
![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/6a61f8d3-d2d6-44e3-89f9-52e82c8ba52b)

* `:sp`/`:split`/`ctrl+w s` split horizontally 

* `:sp file_name` to add to the windows

* `:vs`/`ctrl+w v` vertical split

* `:q`/`ctrl+w q` close the window
* `:on` close all others windows
* `ctrl+w+w` move to the next window
* `ctrl+w h` move left
* `ctrl+w j` move down
* `ctrl+w k` move up
* `ctrl+w l` move right
* `ctrl+w r`/`ctrl+w R` rotate the windows (horizontally)

* `ctrl+w H` move window left
* `ctrl+w J` move window down
* `ctrl+w K` move window up
* `ctrl+w L` move window right















  

















 



















