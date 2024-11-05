Basic Syntax:

cp [options] source destination

Replace the following letters with ["Common Options"]:
-i (interactive): Prompts before overwriting.

-r (recursive): Copy directories recursively.

-v (verbose): Displays detailed copy progress.

-u (update): Copy only when the source file is newer than the destination file or when the destination file is missing.

-f (force): Force the copy by removing the destination file if needed.

-p (preserve): Preserve the file attributes.

Basic File Copy:

sh
cp file1.txt file2.txt
Copies file1.txt to file2.txt.

Copying with Prompt Before Overwriting:

sh
cp -i file1.txt file2.txt
Prompts before overwriting file2.txt.

Recursive Directory Copy:

sh
cp -r dir1/ dir2/
Copies the entire dir1 directory and its contents to dir2.

Copying with Verbose Output:

sh
cp -v file1.txt file2.txt
Displays each step of the copying process.

Updating Existing Files:

sh
cp -u file1.txt file2.txt
Copies file1.txt to file2.txt only if file1.txt is newer or if file2.txt does not exist.

Preserving Attributes:

sh
cp -p file1.txt file2.txt
Copies file1.txt to file2.txt while preserving the file attributes like timestamps and permissions.

Forcing a Copy:

sh
cp -f file1.txt file2.txt
Forces the copy even if file2.txt exists.

Combination of Options:
You can combine options to fit your needs:

sh
cp -r -v -p dir1/ dir2/
Recursively copies dir1 to dir2, preserving file attributes and showing detailed output.

addin new line with cat >>filenamewith extension
command cat >> file.txt
resutls can see below attached file:
![image](https://github.com/user-attachments/assets/966a20d8-f7a9-4144-bc2d-573a55c48ed1)
