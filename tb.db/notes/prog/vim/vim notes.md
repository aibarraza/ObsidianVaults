
| key               | description                                                   |     |     |     |
| ----------------- | ------------------------------------------------------------- | --- | --- | --- |
| w                 | move to beginning of next word                                |     |     |     |
| b                 | move back to beginning of previous word                       |     |     |     |
| e                 | move forward to end of word                                   |     |     |     |
| ge                | goto end of word backward                                     |     |     |     |
|                   |                                                               |     |     |     |
|                   |                                                               |     |     |     |
| W                 | WORD                                                          |     |     |     |
| B                 | BACK                                                          |     |     |     |
| E                 | END                                                           |     |     |     |
| GE                | GOTO END                                                      |     |     |     |
|                   |                                                               |     |     |     |
|                   |                                                               |     |     |     |
| f{character}      | find character                                                |     |     |     |
| t{character}      | until character                                               |     |     |     |
|                   |                                                               |     |     |     |
| F{character}      | Find previous character                                       |     |     |     |
| T{character}      | unTil previous character                                      |     |     |     |
|                   |                                                               |     |     |     |
| ;                 | next search occurrence                                        |     |     |     |
| ,                 | previous search occurrence                                    |     |     |     |
|                   |                                                               |     |     |     |
| 0                 | first character in a line                                     |     |     |     |
| ^                 | first non-blank character in a line                           |     |     |     |
| $                 | end of a line                                                 |     |     |     |
| g_                | non-blank character at the end of a line                      |     |     |     |
|                   |                                                               |     |     |     |
| }                 | move paragraph down                                           |     |     |     |
| {                 | move paragraph up                                             |     |     |     |
|                   |                                                               |     |     |     |
| C-D               | move down half a page                                         |     |     |     |
| C-U               | move up half a page                                           |     |     |     |
|                   |                                                               |     |     |     |
| /{pattern}        | search forward                                                |     |     |     |
| ?{pattern}        | search backward                                               |     |     |     |
|                   |                                                               |     |     |     |
| n                 | next match - repeat search forward                            |     |     |     |
| N                 | previous match - repeat search backwards                      |     |     |     |
|                   |                                                               |     |     |     |
| *                 | forward search word under cursor                              |     |     |     |
| #                 | backward search word under cursor                             |     |     |     |
| /<Enter\>         | run last search forward                                       |     |     |     |
| ?<Enter\>         | run last search backward                                      |     |     |     |
|                   |                                                               |     |     |     |
| gg                | go to the top of the file                                     |     |     |     |
| {line}gg          | go to a specific line                                         |     |     |     |
| G                 | go to the end of the file                                     |     |     |     |
| %                 | jump to matching ({[]})                                       |     |     |     |
|                   |                                                               |     |     |     |
| d                 | delete                                                        |     |     |     |
| c                 | change                                                        |     |     |     |
| y                 | yank                                                          |     |     |     |
| p                 | put (paste)                                                   |     |     |     |
| =                 | format                                                        |     |     |     |
| >                 | adds indentation                                              |     |     |     |
| <                 | removes indentation                                           |     |     |     |
| g~                | toggle case for single character                              |     |     |     |
| gu                | lower case - guw                                              |     |     |     |
| gU                | upper case - gUw                                              |     |     |     |
|                   |                                                               |     |     |     |
| d2w               | delete 2 words                                                |     |     |     |
| d5j               | delete 5 words                                                |     |     |     |
| df'               | delete from cursor to first '                                 |     |     |     |
| dt'               | delete from cursor to including first '                       |     |     |     |
| d/hello           | delete from cursor until string                               |     |     |     |
|                   |                                                               |     |     |     |
| dd                | delete line                                                   |     |     |     |
| cc                | changes line                                                  |     |     |     |
| D                 | delete from cursor to end of line                             |     |     |     |
| yy                | copies/yanks line                                             |     |     |     |
|                   |                                                               |     |     |     |
| a                 | around                                                        |     |     |     |
| i                 | inner                                                         |     |     |     |
|                   |                                                               |     |     |     |
| w                 | word                                                          |     |     |     |
| s                 | sentence                                                      |     |     |     |
| p                 | paragraph                                                     |     |     |     |
| b or ()           | block in parens                                               |     |     |     |
| B or {}           | block in braces/curly brackets                                |     |     |     |
|                   |                                                               |     |     |     |
| "'\`              | block in quotes                                               |     |     |     |
| <>                | block in angle brackets                                       |     |     |     |
| []                | block in brackets                                             |     |     |     |
| t                 | tag                                                           |     |     |     |
|                   |                                                               |     |     |     |
| daw               | delete around word                                            |     |     |     |
| ciw               | change inner word                                             |     |     |     |
| das               | delete around a sentence                                      |     |     |     |
| dis               | delete inner sentence                                         |     |     |     |
| da"               | delete quoted and quotes                                      |     |     |     |
| di"               | delete quoted not quotes                                      |     |     |     |
| ci"               | change within quotes                                          |     |     |     |
| dap               | delete a paragraph                                            |     |     |     |
| dab or da( or da) | delete block surrounded by ()                                 |     |     |     |
| daB or da{ or da} | delete block surrounded by {}                                 |     |     |     |
| dat               | delete an HTML tag                                            |     |     |     |
| cit               | change contents of HTML tag                                   |     |     |     |
|                   |                                                               |     |     |     |
| \.                | repeat last change                                            |     |     |     |
|                   |                                                               |     |     |     |
| x or dl           | deletes the character under cursor                            |     |     |     |
| X or dh           | deletes the character before the cursor                       |     |     |     |
| s or ch           | deletes the character under the cursor and enters insert mode |     |     |     |
|                   |                                                               |     |     |     |
| u                 | UNDO                                                          |     |     |     |
| C-R               | REDO                                                          |     |     |     |
|                   |                                                               |     |     |     |
| i                 | inset text before the cursor                                  |     |     |     |
| a                 | append text after the cursor                                  |     |     |     |
| I                 | insert text at the beginning of a line                        |     |     |     |
| A                 | append text at the end of a line                              |     |     |     |
|                   |                                                               |     |     |     |
| o                 | open a new line below the current line                        |     |     |     |
| O                 | open a new line above the current line                        |     |     |     |
| gi                | go back to the last place you made a change and insert        |     |     |     |
|                   |                                                               |     |     |     |
| C-H               | remove the last character you typed                           |     |     |     |
| C-W               | remove the last word you typed                                |     |     |     |
| C-U               | remove the last line you typed                                |     |     |     |
|                   |                                                               |     |     |     |
| gn                | operate on next match [ n + . ][ e.g. dgn ]                   |     |     |     |
| gN                | operate on previous match [ N + . ][ e.g. dgN ]               |     |     |     |
|                   |                                                               |     |     |     |
| y                 | yank                                                          |     |     |     |
| yy or Y           | yank line                                                     |     |     |     |
| p                 | paste after cursor                                            |     |     |     |
| P                 | paste before cursor                                           |     |     |     |
|                   |                                                               |     |     |     |
| yl                | yank a letter                                                 |     |     |     |
| yaw               | yanks a word                                                  |     |     |     |
| yas               | yanks a sentence                                              |     |     |     |
| yi(               | yanks everything within ()                                    |     |     |     |
|                   |                                                               |     |     |     |
| gp                | same as p but leaves cursor after pasted                      |     |     |     |
| gP                | same as P but leaves cursor after pasted                      |     |     |     |
|                   |                                                               |     |     |     |
| yyp               | duplicate a line                                              |     |     |     |
| yyP               | duplicate a lint and place above                              |     |     |     |
| ddp               | swap line                                                     |     |     |     |
| ddP               | swap lines                                                    |     |     |     |
| yy3p              | duplicate a line thrice                                       |     |     |     |
| xp or dlp         | swap characters                                               |     |     |     |
|                   |                                                               |     |     |     |
|                   |                                                               |     |     |     |


| VISUAL MODE   |                                     |     |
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

| REGISTERS       |                                                             |     |
| --------------- | ----------------------------------------------------------- | --- |
| "               | unnamed register                                            |     |
| a-z             | named registers                                             |     |
| 0               | yank register                                               |     |
| 1-9             | cut registers                                               |     |
|                 |                                                             |     |
| "ayas           | yanks a sentence and stores it in register a                |     |
| "ap             | paste contents of register a                                |     |
|                 |                                                             |     |
| :reg            | view registers                                              |     |
| :reg {register} | view said register                                          |     |
|                 |                                                             |     |
| C-R {register}  | in insert mode, paste contents of register after the cursor |     |
| C-R "           | in insert mode, paste the contents of the unnamed register  |     |
| C-R a           | in insert mode, pastes the contents of register a           |     |
| C-R 0           | in insert mode, pastes the contents of the yank register    |     |
|                 |                                                             |     |
|                 |                                                             |     |

| EX                                       |                                                            |     |
| ---------------------------------------- | ---------------------------------------------------------- | --- |
| :edit or :e {relative-path-to-file}      | open or create a file                                      |     |
| :write or :w                             | save file                                                  |     |
| :quit or :q                              | close file                                                 |     |
| :w!                                      | force save                                                 |     |
| :q!                                      | force quit                                                 |     |
| :wq                                      | save and close                                             |     |
| :wall or :wa                             | save all files                                             |     |
| :qall or :qa                             | close all files                                            |     |
| :wqall or :wqa                           | save and close all files                                   |     |
| :qall! or :qa!                           | close all files without saving                             |     |
|                                          |                                                            |     |
| :[range] command [options]               |                                                            |     |
| :10,12d a                                | delete lines 10-12 and save to register a                  |     |
| :10.+2d a                                | delete lines 10-12 and save to register a                  |     |
| :.,+2d a                                 | delete current line and 2 next ones and save to register a |     |
| :%d                                      | delete whole file                                          |     |
| :0,+10d                                  | delete first 10 lines of file                              |     |
| :.,$d                                    | delete from current line to end of file                    |     |
| :'<,'>d {select then :}                  | in visual mode, delete selected text                       |     |
|                                          |                                                            |     |
| :yank                                    |                                                            |     |
| :put                                     |                                                            |     |
| :copy                                    |                                                            |     |
| :move                                    |                                                            |     |
|                                          |                                                            |     |
| @:                                       | repeat last Ex command                                     |     |
| @@                                       | repeat it again                                            |     |
|                                          |                                                            |     |
| :[range]s/{pattern}/{substitute}/{flags} | search and replace within range                            |     |
| :s/lead/gold                             | replace first occurrence in line of lead with gold         |     |
| :s/lead/gold/g                           | replace all occurrences in current line of lead with gold  |     |
| :%s/led/gold/g                           | replace all occurrences in file of lead with gold          |     |
| i                                        | case insensitive                                           |     |
| c                                        | confirm each substitution                                  |     |
| :%s/^#//                                 | remove one # from all headers in file                      |     |
|                                          |                                                            |     |






:vsp #2  open buffer #2 in vertical split



| FOLDING |                                 |     |
| ------- | ------------------------------- | --- |
| zo      | open single fold under cursor   |     |
| zc      | close the fold under the cursor |     |
|         |                                 |     |
| zr      | reduce folds                    |     |
| zm      | more folds                      |     |
|         |                                 |     |
| zR      | open all folds                 |     |
| zM      | close all folds                  |     |
|         |                                 |     |
