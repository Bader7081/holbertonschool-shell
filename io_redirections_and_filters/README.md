# Redirections

This project covers I/O redirection, pipes, special characters and filters: echo, cat, head, tail, find, wc, sort, uniq, grep, tr, rev, cut, and the /etc/passwd format.

## Scripts

| Script | Description |
|--------|-------------|
| `0-hello_world` | Prints "Hello, World", followed by a new line, to the standard output. |
| `1-confused_smiley` | Displays a confused smiley `"(Ôo)'`. |
| `2-hellofile` | Displays the content of the `/etc/passwd` file. |
| `3-twofiles` | Displays the content of `/etc/passwd` and `/etc/hosts`. |
| `4-lastlines` | Displays the last 10 lines of `/etc/passwd`. |
| `5-firstlines` | Displays the first 10 lines of `/etc/passwd`. |
| `6-third_line` | Displays the third line of the file `iacta`. |
| `7-file` | Creates a file with a very special name (made of backslashes, quotes, `*`, `$`, `?` and `)`) containing `Best School` followed by a new line. |
| `8-cwd_state` | Writes the result of `ls -la` into the file `ls_cwd_content` (overwrites it if it exists, creates it otherwise). |
| `9-duplicate_last_line` | Duplicates the last line of the file `iacta`. |
| `10-no_more_js` | Deletes all the regular files with a `.js` extension in the current directory and all its subfolders. |
| `11-directories` | Counts the number of directories and sub-directories in the current directory, including hidden ones (the current and parent directories are not counted). |
| `12-newest_files` | Displays the 10 newest files in the current directory, one per line, from the newest to the oldest. |
| `13-unique` | Takes a list of words as input (one per line) and prints, sorted, only the words that appear exactly once. |
| `14-findthatword` | Displays lines containing the pattern "root" from the file `/etc/passwd`. |
| `15-countthatword` | Displays the number of lines that contain the pattern "bin" in the file `/etc/passwd`. |
| `16-whatsnext` | Displays lines containing the pattern "root" and 3 lines after them in the file `/etc/passwd`. |
| `18-letteronly` | Displays all lines of the file `/etc/ssh/sshd_config` starting with a letter (capital letters included). |
| `19-AZ` | Replaces all characters `A` and `c` from the input with `Z` and `e` respectively. |
| `20-hiago` | Removes all letters `c` and `C` from the input. |
| `21-reverse` | Reverses its input. |
| `22-users_and_homes` | Displays all users and their home directories, sorted by users, based on `/etc/passwd`. |
