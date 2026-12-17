
# Notes 9 : 
---

## 1. `grep` Command

**Definition:** The `grep` command searches a file for specific words or text and displays matching lines.

### Usage/Formula
``` 
grep "word" filename

```

### Examples

1. Find Honda cars:
``` 
grep "Honda" cars.csv

```


2. Find a username:
``` 
grep "adrian" /etc/passwd

```


3. Find users with bash  :
``` 
grep "/bin/bash" /etc/passwd

```



---

## 2. `awk` Command

**Definition:** The `awk` command selects and displays specific fields or columns from a file.

### Usage/Formula

```
awk -F: '{print $1}' filename

```

> `-F:` tells `awk` to use colons as separators. `$1` represents the first field.

### Examples

1. Display usernames:
``` 
awk -F: '{print $1}' /etc/passwd

```


2. Display usernames and login shells:
``` 
awk -F: '{print $1, $7}' /etc/passwd

```


3. Display columns 1, 3, and 5:
``` 
awk -F, '{print $1, $3, $5}' cars.csv

```



---

## 3. `sed` Command

**Definition:** The `sed` command searches for text and replaces it with different text.

### Usage/Formula

``` 
sed 's/old/new/g' filename

```

> `s` means substitute, and `g` means replace every match on each line.

### Examples

1. Replace semicolons with commas:
``` 
sed 's/;/,/g' cars.csv

```


2. Replace `Honda ` with `Honda_`:
``` 
sed 's/Honda /Honda_/g' cars.csv

```


3. Remove extra spaces around commas:
``` 
sed 's/  ,  /,/g' file.csv

```



---

## 4. Pipes (`|`)

**Definition:** A pipe sends the output of one command directly into another command. This allows commands to work together without creating a separate file.

### Usage/Formula

``` 
command1 | command2

```

### Examples

1. Find Honda cars and count them:
``` 
grep "Honda" cars.csv | wc -l

```


2. List files and sort them:
``` 
ls | sort

```


3. Find Bash users and display their usernames:
```bash
grep "/bin/bash" /etc/passwd | awk -F: '{print $1}'

```



---

## 5. Saving Output to a File (`>`)

**Definition:** The `>` symbol saves command output to a file. It creates the file if it does not exist or replaces its contents if it already exists.

### Usage/Formula

```bash
command > filename

```

### Examples

1. Save a list of files:
```  
ls > myfiles.txt

```


2. Save the first line of a CSV file:
```  
head -n 1 cars.csv > header.txt

```


3. Save usernames:
```  
awk -F: '{print $1}' /etc/passwd > users.txt

```



---

## 6. Appending Output to a File (`>>`)

**Definition:** The `>>` symbol adds command output to the end of a file without deleting its existing contents.

### Usage/Formula

```  
command >> filename

```

### Examples

1. Add text to a file:
```  
echo "My Linux notes" >> notes.txt

```


2. Add Honda records to a file:
```  
grep "Honda" cars.csv >> honda1.csv

```


3. Add usernames to an existing file:
```  
awk -F: '{print $1}' /etc/passwd >> users.txt

```

