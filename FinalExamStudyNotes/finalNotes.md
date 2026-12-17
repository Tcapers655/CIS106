# CIS106 Final Exam Study Notes

## 1. How to Clone a GitHub Repository
1. Go to the project page on GitHub and click the green **Code** button to copy the link.
2. Open your terminal and go to the folder you want.
3. Run the clone comand:


```git clone [https://github.com/username/project-name.git](https://github.com/username/project-name.git)```


## 2. How to Use Git Commands
* ```git status``` — Shows changed or new files.
* `git add filename` — Puts a file in the ready pile (`git add .` adds all files).
* `git commit -m "message"` — Saves your changes with a short note.
* `git push` — Sends your saved changes to GitHub.
* `git pull` — Downloads new changes from GitHub.


## 3. How to Write a Markdown File with Images and Proper Formatting
* **Headings:** Use `#`, `##`, or `###` for titles.
* **Bold & Italic:** Use `**bold**` or `*italic*`.
* **Lists:** Use `-` for bullets or `1.` for numbers.
* **Code blocks:** Use plain triple backticks ```` ``` ```` without a language name after them for clean formating.
* **Images:** Put `!`, `[alt text]`, and `(image path)`:


## 4. How to Convert a Markdown File to PDF
You can turn a `.md` file into a `.pdf` file using the installed tool with a right click, then pressing convert to pdf



## 5. How to Compress (Zip) a Directory in Debian
In Debian Linux, you can pack a folder and everything inside it into a `.zip` file using `zip -r`.



```zip -r my_project.zip my_project/``` 

* `-r` means recursive (include subfolders and files inside the direcotry).

## 6. Absolute Paths vs. Relative Paths
A **path** is like a street address that tells Linux where a file lives.
* **Absolute path:** Starts at the very top `/` (root) and gives the full address from anywhere.
* **Relative path:** Starts from where you are right now (`.` is here, `..` is one folder up).


```touch /home/student/Desktop/hello.txt```
```touch reminder.txt```

## 7. How to Work with Manual Pages (`man`)


```man cat```

* Press **Space** to go down a page, **b** to go up, and **q** to quit.

## 8. How to Search for Specific Words in Manual Pages
Inside an open man page, type `/` and a word, then press **Enter**. Press **n** for the next match.


```/ignore case```


* To search man page summaries from the terminal, use `man -k`:


```man -k copy```

## 9. How to Redirect Output (`>`, `>>`, and `|`)
**Redirection** sends command output to a file or another command instead of just the screen.
* `>` — Saves output to a file and **replaces** old text.
* `>>` — Saves output and **adds** it to the end of a file.
* `|` — Sends output from one command into the next command.

## 10. How to Append Command Output to a File
Use `>>` to add new lines to a file without erasing what is already there.

```date >> activity.log```
```grep "error" system.log >> issues.txt```


## 11. How and When to Use Pipes
A **pipe** (`|`) connects two commands so the first command's output feeds the second command. Use it when you want to filter, sort, or count results in steps.


```grep "apple" fruit.txt | wc -l```
```ls | sort```

## 12. How to Use `echo` and Redirection to Create a File
The `echo` command prints text, and `>` puts that text into a new file.


```echo "Welcome to Linux class!" > welcome.txt```
```echo "Good luck!" >> welcome.txt```


## 13. How to Use Wildcards to Copy and Move Multiple Files
**Wildcards** match patterns in file names: `*` matches any characters, and `?` matches one character.

```cp *.txt backup/```
```mv report?.csv spreadsheets/```

## 14. How to Use Brace Expansion to Create Directory Structures
**Brace expansion** uses `{}` to make lists of folders or names in one command.

```mkdir -p projects docs pictures```
```mkdir -p website/{css,js,images}```


## 15. How to Create a Simple Hello World Shell Script
A **shell script** is a text file of commands you can run together. First make the file, add `#!/bin/bash` and your command, give it run permission with `chmod +x`, and run it.

``` bash
touch hello.sh
echo '#!/bin/bash' > hello.sh
echo 'echo "Hello, World!"' >> hello.sh
chmod +x hello.sh
./hello.sh
```

## 16. How to Use Variables in a Shell Script
A **variable** stores a word or number for a script to use. Do not put spaces around `=`, and use `$` to read the value.

``` bash

#!/bin/bash
student_name="Maya"
echo "Hi $student_name!"

```
Run it with `./greet.sh` after `chmod +x greet.sh`.

## 17. Linux Command Reference

### a. `awk`
* **Definition:** Splits lines into columns (fields) so you can print specific parts.
* **Syntax:** `awk -F'delimiter' '{print $1}' filename`
* **Examples:**

``` bash

awk -F: '{print $1}' /etc/passwd
awk -F, '{print $2}' grades.csv

```

### b. `cat`
* **Definition:** Shows a file's contents on the screen or joins files together.
* **Syntax:** `cat [options] filename`
* **Examples:**

``` bash

cat notes.txt
cat file1.txt file2.txt > combined.txt

```

### c. `cp`
* **Definition:** Copies files or folders to another spot or new name.
* **Syntax:** `cp [options] source destination`
* **Examples:**

``` bash

cp essay.txt essay_backup.txt
cp -r my_folder backup_folder

```

### d. `cut`
* **Definition:** Cuts out specific characters or columns from each line.
* **Syntax:** `cut -d'delimiter' -f<fields> filename`
* **Examples:**

``` bash

cut -d: -f1 /etc/passwd
cut -c1-5 word.txt

```

### e. `grep`
* **Definition:** Searches files and shows lines that match a word or pattern.
* **Syntax:** `grep [options] "pattern" filename`
* **Examples:**

``` bash

grep "apple" list.txt
grep -i "hello" greeting.txt

```

### f. `head`
* **Definition:** Shows the first lines of a file (10 lines by default).
* **Syntax:** `head [-n number] filename`
* **Examples:**

``` bash

head story.txt
head -n 5 story.txt

```

### g. `ls`
* **Definition:** Lists the files and folders inside a directory.
* **Syntax:** `ls [options] [directory]`
* **Examples:**

``` bash

ls
ls -l

```

### h. `man`
* **Definition:** Opens the manual page that explains a command.
* **Syntax:** `man command_name`
* **Examples:**

``` bash

man cp
man mkdir

```

### i. `mkdir`
* **Definition:** Makes one or more new folders.
* **Syntax:** `mkdir [options] directory_name`
* **Examples:**

``` bash

mkdir homework
mkdir -p a/b/c

```

### j. `mv`
* **Definition:** Moves a file or folder, or renames it.
* **Syntax:** `mv [options] source destination`
* **Examples:**

``` bash

mv oldname.txt newname.txt
mv notes.txt school/

```

### k. `tac`
* **Definition:** Prints a file's lines backwards, from bottom to top.
* **Syntax:** `tac [options] filename`
* **Examples:**

``` bash

tac log.txt
tac chat.txt | head -n 5

```

### l. `tail`
* **Definition:** Shows the last lines of a file (10 lines by default).
* **Syntax:** `tail [-n number] filename`
* **Examples:**

``` bash

tail story.txt
tail -n 3 story.txt

```

### m. `touch`
* **Definition:** Makes a new empty file or updates a file's time stamp.
* **Syntax:** `touch filename`
* **Examples:**

``` bash

touch todo.txt
touch a.txt b.txt

```

### n. `tr`
* **Definition:** Swaps or deletes characters from text coming in.
* **Syntax:** `tr [options] SET1 [SET2]`
* **Examples:**

``` bash

echo "hello" | tr 'a-z' 'A-Z'
echo "123-abc-456" | tr -d '0-9'

```

### o. `tree`
* **Definition:** Shows folders and files as a branching tree.
* **Syntax:** `tree [options] [directory]`
* **Examples:**

``` bash

tree
tree -L 2

```
