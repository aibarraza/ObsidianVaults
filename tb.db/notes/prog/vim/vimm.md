
|        | MOVEMENT                |
| ------ | ----------------------- |
| h      | move cursor to the left |
| j      | move down               |
| k      | move up                 |
| l      | move right              |
| i      | Go into Insert mode     |
| \<ESC> | Go Back to Normal Mode  | 
|        |                         |

---
|     | MOVE FAST WORD BY WORD             |
| --- | ---------------------------------- |
| w   | move to the beginning of next word |
| b   | move to beginning of previous word |
| e   | move to end of next word           |
| ge  | move to end of previous word       |
|     |                                    |
| W   | move to the beginning of next WORD |
| B   | move to beginning of previous WORD |
| E   | move to end of next WORD           |
| gE  | move to end of previous WORD       |
|     |                                    |

---
|              | FIND CHARACTERS                       |
| ------------ | ------------------------------------- |
| f{character} | find next occurrence of character     |
| F{character} | find previous occurrence of character |
|              |                                       |
| t{character} | unTil character                       |
| T{character} | unTil previous character              |
|              |                                       |
| ;            | next occurrence of character          |
| ,            | previous occurrence of character      |
|              |                                       |

---
|     | MOVE EXTREMELY HORIZONTALLY                         |
| --- | --------------------------------------------------- |
| 0   | moves to the first character of a line              |
| ^   | moves to the first non-blank character of a line    |
| $   | moves to the end of the line                        |
| g_  | moves to the non-blank character at the end of line |
|     |                                                     |

---
|        | MOVE FASTER VERTICALLY            |
| ------ | --------------------------------- |
| }      | move down a paragraph             |
| {      | move up a paragraph               |
| \<C-D> | move down half a page             |
| \<C-U> | move up half a page               |
| \<C-B> | move up full page                 |
| \<C-F> | move down full page               |
| \<C-Y> | scroll up without moving cursor   |
| \<C-E> | scroll down without moving cursor |
| zt     | put cursor at top of screen       |
| zz     | put cursor at middle of screen    |
| zb     | put cursor at bottom of screen    |
|        |                                   |

---
|            | HIGH PRECISION VERTICAL MOTIONS WITH SEARCH |
| ---------- | ------------------------------------------- |
| /{pattern} | search regex pattern forward                |
| ?{pattern  | search regex pattern backward               |
|            |                                             |
| /          | repeat last search forward                  |
| ?          | repeat last search backward                 |
|            |                                             |
| n          | next match - repeat search forward          |
| N          | previous match - repeat search backwards    |
|            |                                             |

--- 
|                 | MOVE FASTER WITH COUNTS                |
| --------------- | -------------------------------------- |
| {count}{motion} | repeat {motion} {count} times          |
| 2w              | jump to second word                    |
| 4f"             | jump to fourth occurrence of "         |
| 2]m             | go to beginning of second method       |
| 3/cucumber      | jump to third match of "cucumber"      |
| 6+              | 6x go down to line start               |
|                 |                                        |

---
|     | MOVE SEMANTICALLY                     |
| --- | ------------------------------------- |
| gd  | go to definition of word under cursor |
| gf  | go to file for file under cursor      |
|     |                                       |

---
|          | MORE NIFTY CORE MOTIONS                   |
| -------- | ----------------------------------------- |
| gg       | go to the top of the file                 |
| {line}gg | go to {line}                              |
| GG       | go to the end of a file                   |
| %        | jump to matching ({[]})                   |
| 6+       | 6x go down to line start                  |
| gUaW     | capitalize a WORD                         |
| 3ce      | 3x change to word end                     |
| 4$       | 4x go to end of line                      |
| d]m      | delete to start of next method            |
| *        | find next occurrence of word under cursor |
| \[I      | list occurrences of word under cursor     |
|          |                                           |

---
|         | EDIT LIKE MAGIC WITH VIM OPERATORS          |
| ------- | ------------------------------------------- |
| d       | delete                                      |
| c       | change                                      |
| y       | yank (copy)                                 |
| p       | put (paste)                                 |
| g~      | toggle case for single character            |
| >       | adds indentation                            |
| <       | removes indentation                         |
| =       | format                                      |
|         |                                             |
|         | {operator} {count} {motion}                 |
| d2w     | delete 2 words                              |
| d5j     | delete 5 lines down                         |
| df'     | delete from cursor to and including first ' | 
| dt'     | delete from cursor until first '             |
| d/hello | delete from cursor until string             |
|         |                                             |
|         |                                             |

---
|     | LINEWISE OPERATORS                |
| --- | --------------------------------- |
| dd  | delete line                       |
| cc  | changes line                      |
| D   | delete from cursor to end of line |
| yy  | copies/yanks line                 |
| g~~ | switch case of a line             |
| >>  | shift line right                  |
| <<  | shift line left                   |
| ==  | format line                       |
|     |                                   |
|     |                                   |

---
|       | CAPITAL CASE OPERATORS                    |
| ----- | ----------------------------------------- |
| D     | delete from cursor to end of line         |
| C     | change from cursor to the end of the line |
| Y, yy | yank line                                 |
| P     | put before the cursor                     |
|       |                                           |
|       |                                           |

---
|                          | TEXT OBJECTS                              |
| ------------------------ | ----------------------------------------- |
| {operator}a{text-object} | apply operator to all text-objects        |
|                          | including trailing whitespace             |
|                          |                                           |
| {operator}i{text-object} | apply operator inside text-object         |
|                          |                                           |
| diw                      | delete inner word                         |
| daw                      | delete a word                             |
| dis                      | delete inner sentence                     |
| das                      | delete a sentence                         |
| dip                      | delete inner paragraph                    |
| dap                      | delete a paragraph                        |
| di( or dib               | delete inside parentheses                 |
| da( or dab               | delete inside parentheses and parentheses |
| di{ or diB               | delete inside braces                      |
| da{ or daB               | delete inside braces and braces           |
| di\[                     | delete inside brackets                    |
| da\[                     | delete inside brackets and brackets       |
| di"                      | delete inside quotes                      |
| da"                      | delete inside quotes and quotes           |
| dit                      | delete inside tag                         |
| dat                      | delete inside tag and tag                 |
| ciw                      | change inner word                         |
| cit                      | change inside tag                         |
|                          |                                           |
|                          |                                           |

---
|     | REPEAT LAST CHANGE     |
| --- | ---------------------- |
| .   | repeat the last change |
|     |                        |
|     |                        |

---
|         | CHARACTER EDITING COMMANDS           |
| ------- | ------------------------------------ |
| x or dl | delete a character                   |
| X or dh | delete a character before the cursor |
| s or cl | change a character                   |
| ~       | switch case of a character           |
|         |                                      |
|         |                                      |

---
|      |VISUAL MODE   |                                     |     |
| ------------- | ----------------------------------- | --- |
| v             | character-wise                      |     |
| V             | line-wise                           |     |
| C-V           | block-wise                          |     |
|               |                                     |     |
| C-V           | Enter block-wise                    |     |
| G             | Goto end                            |     |
| I             | Insert at the beginning of the line |     |
| ESC           |                                     |     |
| C-V           | Enter block-wise                    |     |
| G             | Goto end                            |     |
| $             | Goto end of lines                   |     |
| A             | Append to end of lines              |     |
| ESC           |                                     |     |
| Insert before | V-Block, G, I, type, ESC            |     |
| Append after  | V-Block, G, $, A, type, ESC         |     |
|               |                                     |     |
|               |                                     |     |


hjkl / HJL
inset
esc
append
0^
word
end
back
delete / dd
yank / yy
paste

