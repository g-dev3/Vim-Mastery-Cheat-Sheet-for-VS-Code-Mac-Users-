# 🧭 Vim Mastery Cheat Sheet for VS Code (Mac Users)
---

## 🧭 Movement / Navigation

### 🔹 Basic cursor moves
| Action     | Keys | Meaning |
| ---------- | ---- | ------- |
| Move left  | `h`  | ←       |
| Move down  | `j`  | ↓       |
| Move up    | `k`  | ↑       |
| Move right | `l`  | →       |

### 🔹 Word-level jumps
| Action              | Keys | Meaning                            |
| ------------------- | ---- | ---------------------------------- |
| Next word start     | `w`  | Jump forward to start of next word |
| Next word end       | `e`  | Jump forward to end of word        |
| Previous word start | `b`  | Jump backward to beginning of word |

### 🔹 Line-level jumps
| Action                    | Keys            | Meaning                    |
| ------------------------- | --------------- | -------------------------- |
| Start of line             | `0` (zero)      | Jump to line start         |
| First non-space character | `^`             | Jump to first text of line |
| End of line               | `$`             | Jump to line end           |
| Go to specific line       | `:10` (example) | Go to line 10              |
| Top of file               | `gg`            | Go to first line           |
| Bottom of file            | `G`             | Go to last line            |

### 🔹 Paragraph / Section jumps
| Action             | Keys |
| ------------------ | ---- |
| Next paragraph     | `}`  |
| Previous paragraph | `{`  |

### 🔹 Searching / Finding
| Action                 | Keys               | Meaning                |
| ---------------------- | ------------------ | ---------------------- |
| Search text forward    | `/word` then Enter | Finds “word” forward   |
| Search backward        | `?word` then Enter | Finds “word” backward  |
| Next search result     | `n`                | Move to next match     |
| Previous search result | `N`                | Move to previous match |

---

## ✂️ Editing / Deleting
| Action                | Keys       | Meaning                           |
| --------------------- | ---------- | --------------------------------- |
| Delete one character  | `x`        | Like Backspace                    |
| Delete a word         | `dw`       | Delete word forward               |
| Delete to end of line | `d$`       | Delete from cursor to end of line |
| Delete entire line    | `dd`       | Cut the line                      |
| Undo                  | `u`        | Undo last change                  |
| Redo                  | `Ctrl + r` | Redo                              |

---

## ✍️ Insert / Write Mode
| Action                  | Keys  | Meaning                  |
| ----------------------- | ----- | ------------------------ |
| Insert before cursor    | `i`   | Start typing             |
| Insert at start of line | `I`   | Insert at beginning      |
| Append after cursor     | `a`   | Move right and insert    |
| Append at end of line   | `A`   | Insert at line end       |
| Open new line below     | `o`   | New line & insert mode   |
| Open new line above     | `O`   | Line above & insert mode |
| Exit insert mode        | `Esc` | Go back to normal mode   |

---

## 📋 Copy / Paste (Yank & Put)
| Action             | Keys | Meaning             |
| ------------------ | ---- | ------------------- |
| Copy (yank) a word | `yw` | Copy word           |
| Copy a line        | `yy` | Copy line           |
| Paste below        | `p`  | Paste after cursor  |
| Paste above        | `P`  | Paste before cursor |

---

## 📑 Visual (Selection) Mode
| Action                  | Keys       | Meaning                      |
| ----------------------- | ---------- | ---------------------------- |
| Enter visual mode       | `v`        | Start selecting text         |
| Enter line visual mode  | `V`        | Select full lines            |
| Enter block visual mode | `Ctrl + v` | Select block (columns)       |
| Copy selected text      | `y`        | Yank selection               |
| Delete selected text    | `d`        | Delete selection             |
| Change selected text    | `c`        | Delete and enter insert mode |

---

## ⚡ Other Handy Moves
| Action                       | Keys          |
| ---------------------------- | ------------- |
| Repeat last command          | `.`           |
| Join next line to current    | `J`           |
| Indent right                 | `>>`          |
| Indent left                  | `<<`          |
| Save file                    | `:w`          |
| Quit                         | `:q`          |
| Save & quit                  | `:wq` or `ZZ` |
| Force quit (discard changes) | `:q!`         |

---

## 🔄 Undo & Redo in Vim (VS Code)
| Action   | Shortcut   | Description            |
| -------- | ---------- | ---------------------- |
| Undo     | `u`        | Undo the last change   |
| Redo     | `Ctrl + r` | Redo the undone change |

---

## 🧭 Navigation (fast movement)
| Action                      | Shortcut   | Meaning                     |
| --------------------------- | ---------- | --------------------------- |
| Jump half page down         | `Ctrl + d` | “Down” half screen          |
| Jump half page up           | `Ctrl + u` | “Up” half screen            |
| Jump full page down         | `Ctrl + f` | Forward (page down)         |
| Jump full page up           | `Ctrl + b` | Backward (page up)          |
| Center the screen on cursor | `zz`       | Keeps your view focused     |
| Move to matching bracket    | `%`        | Works with `{}`, `[]`, `()` |

---

## ✂️ Editing Faster
| Action                       | Shortcut        | Meaning                                   |
| ---------------------------- | --------------- | ----------------------------------------- |
| Delete and enter insert mode | `cc`            | Replace full line                         |
| Change word                  | `cw`            | Delete word and insert new one            |
| Replace one character        | `r` + (any key) | Replace current char                      |
| Repeat last edit             | `.`             | Super useful when editing similar lines   |
| Join next line               | `J`             | Merge next line with current              |
| Indent right                 | `>>`            | Add one tab indent                        |
| Indent left                  | `<<`            | Remove one tab indent                     |

---

## 📋 Yank (Copy) & Paste Smartly
| Action       | Shortcut | Meaning           |
| ------------ | -------- | ----------------- |
| Copy 3 lines | `3yy`    | Copies 3 lines    |
| Paste below  | `p`      | Paste after line  |
| Paste above  | `P`      | Paste before line |

---

## 🔍 Searching & Replacing
| Action                | Shortcut        | Meaning                      |
| --------------------- | --------------- | ---------------------------- |
| Search forward        | `/text`         | Find “text” downward         |
| Search backward       | `?text`         | Find “text” upward           |
| Next match            | `n`             | Go to next result            |
| Previous match        | `N`             | Go back to previous          |
| Replace word globally | `:%s/old/new/g` | Replace all “old” with “new” |

---

## 🧠 Marks & Jumps
| Action                     | Shortcut   | Meaning                        |
| -------------------------- | ---------- | ------------------------------ |
| Set mark `a`               | `ma`       | Mark current place             |
| Jump to mark `a`           | `'a`       | Go back later to that position |
| Jump back to last position | `Ctrl + o` | Previous cursor place          |
| Jump forward again         | `Ctrl + i` | Opposite of `Ctrl + o`         |

---

## 💾 File & VS Code Controls
| Action              | Shortcut      | Meaning                |
| ------------------- | ------------- | ---------------------- |
| Save file           | `:w`          | Write (save) changes   |
| Quit                | `:q`          | Exit                   |
| Save and quit       | `:wq` or `ZZ` | Save + Exit            |
| Quit without saving | `:q!`         | Force quit             |
| Open file           | `:e filename` | Edit/open another file |

---

## 🪄 VS Code Specific (with Vim)
| Action                | Shortcut          | Meaning                     |
| --------------------- | ----------------- | --------------------------- |
| Open Command Palette  | `Cmd + Shift + P` | Run VS Code commands        |
| Open new file tab     | `Cmd + N`         | New file                    |
| Close current tab     | `Cmd + W`         | Close editor tab            |
| Split editor          | `Cmd + \\`        | Open two side-by-side files |
| Switch between splits | `Ctrl + W` + `w`  | Cycle through splits        |

