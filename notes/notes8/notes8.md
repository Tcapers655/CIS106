# Notes 8

## Command Definitions

1. cat command

**Definition**

   * The cat command stands for concatenate and displays the contents of a file directly in the terminal. It can also display multiple files together.

**Usage/Formula**

   ```bash
   cat [option] [filename]
   ```

**Example**

   ```bash
   cat access.log
   ``` 
   -- Displays the contents of the access.log file.

2. tac command

**Definition**

   * The tac command displays the contents of a file in reverse order, starting with the last line and working toward the first line.

**Usage/Formula**

   ```bash
   tac [option] [filename]
   ```

**Example**

   ```bash
   tac access.log
   ```
   -- Displays the contents of access.log in reverse line order.

3. head command

**Definition**

   * The head command displays the beginning of a file. By default, it displays the first 10 lines, but the number of lines can be changed using an option.

**Usage/Formula**

   ```bash
   head [option] [filename]
   ```

**Example**

   ```bash
   head -n 15 access.log
   ```
   -- Displays the first 15 lines of access.log.

   ```bash
   head -n 1 access.log
   ```
   -- Displays only the first line of the file.

4. tail command

**Definition**

   * The tail command displays the ending portion of a file. By default, it displays the last 10 lines, but the number of lines can be changed using an option.

**Usage/Formula**

   ```bash
   tail [option] [filename]
   ```

**Example**

   ```bash
   tail -n 15 access.log
   ```
   -- Displays the last 15 lines of access.log.

   ```bash
   tail -n 1 access.log
   ```
   -- Displays only the last line of the file.

5. cut command

**Definition**

   * The cut command extracts specific information from a file by selecting certain fields, characters, or bytes.

**Usage/Formula**

   ```bash
   cut [option] [filename]
   ```

**Example**

   ```bash
   cut -d ' ' -f 3 access.log
   ```
   -- Displays only the usernames from the third field of access.log.

   ```bash
   cut -d ' ' -f 3,4 access.log
   ```
   -- Displays the usernames and endpoints from the file.

   ```bash
   cut -d ' ' -f 3,4 --output-delimiter=' accessed: ' access.log
   ```
   -- Displays the username and endpoint with the word accessed between them.

6. sort command

**Definition**

   * The sort command organizes the lines in a file alphabetically or numerically. It can also organize information based on a specific field.

**Usage/Formula**

   ```bash
   sort [option] [filename]
   ```

**Example**

   ```bash
   sort access.log
   ```
   -- Sorts the contents of access.log alphabetically.

   ```bash
   sort -k3,3 access.log
   ```
   -- Sorts the logs alphabetically by username using the third field.

   ```bash
   sort -k4,4 access.log
   ```
   -- Sorts the logs alphabetically by endpoint using the fourth field.

   ```bash
   sort -k3,3 access.log -o sorted_access_log_by_uname.log
   ```
   -- Sorts the logs by username and saves the output into a new file.

7. wc command

**Definition**

   * The wc command stands for word count and is used to count the number of lines, words, bytes, or characters in a file.

**Usage/Formula**

   ```bash
   wc [option] [filename]
   ```

**Example**

   ```bash
   wc -l access.log
   ```
   -- Counts the total number of lines in the file.

   ```bash
   wc -w access.log
   ```
   -- Counts the total number of words in the file.

   ```bash
   wc -c access.log
   ```
   -- Counts the total number of bytes in the file.

   ```bash
   wc -m access.log
   ```
   -- Counts the total number of characters in the file.