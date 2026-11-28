UXNED - an [UXN](https://sr.ht/~rabbits/uxn/) console text editor to complete the console suite
-----------------------
(and make varvara any useful on a 128K Spectrum w/o the graphical system, which is too heavy for the machine)<br>
(as UXN uses an external host OS, it is assumed to use its editor; this is a "self-hosting" effort)

Inspired by POSIX/Collapse ed

'#' = command mode<br>
'>' = edit mode<br><br>

q = exit<br>
[number]a = append after the current line<br>
[number]i = insert before the current line<br>
[number] = change current line<br>
$ = change the current to the last line<br>
[number]. = print the current line (with the line number)<br>
[number]c = replace the current line<br>
[from],[to] = command range for p d w<br>
[num/range]p = print (w/o numbers)<br>
[num/range]d = delete the current line<br>
[num/range]w [filename] = write/overwrite the file (prints the file length saved)<br>
r [filename] = read and append to the end of the text (prints free memory and the file length loaded)<br><br>

Enter the 0a command to start the new text if/when the command mode crashes after the 1,$d memory wipeout.<br>
It's either a bug or a feature.<br>
