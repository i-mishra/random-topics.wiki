# Move cursor
```
    b - Previous Word
    w - Next Word
    Ctrl+b - Previous Page
    Ctrl+f - Next Page
    ^ - move the cursor to the start of the string in current line (similar to 0 but leaves the spaces at the start)
    $ - move the cursor to the end of the current line
    l - move the cursor one character to the right
    h - move the cursor one character to the left
    k - move the cursor up one row
    j - move the cursor down one row
    G - move the cursor to the bottom of the file
    1G - move the cursor to the top of the file
    nG - move the cursor to line number n
    H - move the cursor to the top row on the screen
    M - move the cursor to the middle row on the screen
    L - move the cursor to the last row on the screen
```
# Enter Insert mode
```
    i - insert text immediately before current cursor position
    a - append text immediately after current cursor position
    o - open line below current one for input
    O - open line above current one for input
    I - insert to beginning of current line
    A - append text to end of current line  
```
# Delete text 
All the deleted texts gets stored in buffer, and thus in vi "delete" is equivalent to "cut"
```
    D - delete to end of current line (and stores in buffer)
    dw - delete current word starting from current cursor position (and stores in buffer)
    dG - delete to bottom of file (and stores in buffer)
    ndd - delete n lines (and stores in buffer)
    dd - delete current line (and stores in buffer)
    d% - delete to the matching bracket, brace, or parenthesis (and stores in buffer)
    x - delete the character under the cursor (and stores in buffer)
```
Last 9 deleted texts are by default stored in buffer. To paste any of those buffer you can use `"5p` where 5 could be replaced with any number from 1 to 9.

# Undo/Repeat
```
    u - undo the last action
    . - repeats the last command
```
# Search text (e.g. `asd`)
```
    /asd - Search forward
    ?asd - Search backward
    n - Repeat search
    N - Repeat search reverse
    ctrl+g - Display current line number and file information
```
# Save file
```
    :w - write the file and save the changes
    :w name - write the file and save the changes into a file with the new name
    :x,y w name - write only the lines x to y to the file
    :wq - write and quit
```
# Work across files
```
    :r filename - insert filename content in current file after current line
    :r!cmd - execute the shell command cmd and inserts output at the point of the cursor
    :e newfile - edit file named newfile
    :30,60w newfile - Write lines 30 to 60 from current file in file named newfile
```
# Other edit shortcuts (e.g. text 'string')
```
    J - join next line to current line
    x - delete the character under the cursor
    sstring ESC - substitute the character under the cursor with string
    Sstring ESC - substitute the rest of the line with string
    cwstring ESC - change current word to string
    c$string ESC - change from cursor to end of line with string
    ccstring ESC - change current line to string
```
# Copy(Yank) & Paste
```
    yy - yank current line into a temporary buffer, where they are saved for later use
    p - paste the buffer (previously yanked lines) after cursor
    P - paste the buffer (previously yanked lines) before cursor
    10yy - copy/yank 10 lines (starting current line) in buffer. 10 can be replaced with with any number
    "ayy - copy/yank a line in buffer a (you can replace a with any alphabet a-z)
    "x9yy - copy/yank 9 lines in buffer x
    "ap - paste the buffer named "a" after cursor
    "2p - paste the 2nd last deleted text after the cursor
```
There is only one default buffer. To move two things, or to yank and put with other work in between, you can save to named buffers. For example `ayy will yank a line in buffer a. Then buffer a can be pasted using ap`
# Search and Replace
```
    :[address]s/old_text/new_text/
    Address components:
        . - Current line
        n - Line number n
        .+m - line number "current-line-number + m
        $ - Last line
        /string/ - A line that contains "string"
        % - Entire file
        [addr1],[addr2] - Specifies a range
```
- Example-1: The following example replaces only the first occurrence of Banana with Kumquat in each of 11 lines (starting with the current line and continuing for the 10 that follow)
        `:.,.+10s/Banana/Kumquat`
- Example-2: The following example replaces every occurrence (caused by the g at the end of the command) of apple with pear
        `:%s/apple/pear/g`
- Example-3: The following example removes the last character from every line in the file. Use it if every line in the file ends with `^M` as the result of a file transfer. Execute it when the cursor is on the first line of the file.
        `:%s/.$//`

# Parameters
```
    :set number - Show line numbers
    :set nonumber - Don’t show line numbers
    :set showmode - Display mode on last line of screen
    :set noshowmode - Turn off showmode
    :set autoindent - Indent after carriage return
    :set noautoindent - Turn off autoindent
    :set showmatch - Show matching sets of parentheses as they are typed
    :set noshowmatch - Turn off showmatch
    :set all - Show values of all possible parameters
```
# Advance
```
    0 - move the cursor to the beginning of the current line
    fc - find & move to c in current line
    ; - repeat find & move (move to next c)
    d) - delete a sentence (sentences are delimited by TWO spaces)
    d” - delete to the last place we jumped from
    dtp - delete through the letter p, but leaves the p
    dfp - delete to and including the letter p
    r* - replacs the character under the cursor with *
    :set list - Show invisible characters
    :set nolist - Don’t show invisible characters
```
# Examples
- Copy 10 lines of text (starting current/cursor line) from current file, open a file named newfile and paste the content there
```
    “a10yy - yank 10 lines to buffer a
    :w - write work buffer
    :e newfile - edit newfile
    “ap - put text from a after cursor
```
- Write lines 30 to 60 from current file in a file a named newfile => `:30,60w newfile`