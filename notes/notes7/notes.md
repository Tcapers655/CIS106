# Notes 7 


# Wildcards and Brace Expansion

## 1. How to Use Wildcards

### A. Asterisk (`*`)

**Definition:**  
The asterisk matches zero or more characters in a filename.

**Examples:**

1. List all files ending in `.txt`:

   ```ls *.txt```


2. List all files that begin with `image`:

   ```ls image*```

3. Move all JPG files into the `images` directory:


   ```mv *.jpg images/```

### B. Question Mark (`?`)

**Definition:**  
The question mark matches exactly one character in a filename. 
**Examples:**

1. List files named `file1.txt`, `file2.txt`, etc.:

   ```ls file?.txt ```

2. List post pages like `post1.html`, `post2.html`, and `post3.html`:

   ```ls post?.html```

3. Move files with exactly two characters after `photo_` into a directory:

   ``` mv photo_??.jpg selected/```

### C. Square Brackets (`[]`)

**Definition:**  
Square brackets match exactly one character from a specified group of characters. 
**Examples:**

1. List files named `file1.txt`, `file2.txt`, or `file3.txt`:

   ```ls file[123].txt ```

2. List files beginning with either `a`, `b`, or `c`:

   ```ls [abc]*```

3. List files named `report1.pdf` through `report9.pdf`:

   ``` ls report[1-9].pdf ```



## 2. How to Use Brace Expansion to Create Entire Directory Structures


### Example 1: Create Multiple Directories

Create three directories named `Documents`, `Pictures`, and `Videos`:

```mkdir -p {Documents,Pictures,Videos}```


**creates all three directories in the current location.**

### Example 2: Create Nested Directories

Create music directories for two genres, each containing three types of files:

```mkdir -p music/{jazz,rock}/{mp3files,videos,oggfiles}```

