# Create Hash Values

## Project Description

In this scenario, I need to investigate whether two files are identical or different.

--- 

## Task 1: Generate Hashes For Files

In this task, I need to display the contents of each of these files. I will then generate a hash value for each of these files and send the values to new files, which I'll then use to examine the differences in these values later.

```bash
ls
```
```text
file1.txt
```

`ls` lists the files and directories in my current location. Here it shows me `file1.txt` and `file2.txt`.

```bash
cat file1.txt
```
```text
X5O!P%@AP[4\PZX54(P^)7CC)7}$EICAR-STANDARD-ANTIVIRUS-TEST-FILE!$H+H*
```
```bash
cat file2.txt
```
```text
X5O!P%@AP[4\PZX54(P^)7CC)7}$EICAR-STANDARD-ANTIVIRUS-TEST-FILE!$H+H*
```
`cat` displays a file's contents in the terminal. The content of these two files appear to be identical.

```bash
sha256sum file1.txt
```
```text
131f95c51cc819465fa1797f6ccacf9d494aaaff46fa3eac73ae63ffbdfd8267  file1.txt
```
```bash
sha256sum file2.txt
```
```text
2558ba9a4cad1e69804ce03aa2a029526179a91a5e38cb723320e83af9ca017b  file2.txt
```
Used the `sha256sum` command to generate the hash for both files. They are different.

## Task 2 - Compare hashes

```bash
sha256sum file1.txt >> file1hash
sha256sum file2.txt >> file2hash
```
I wrote the hashes to two separate files and I will then compare them to find the difference.

```bash
cat file1hash
```
```text
131f95c51cc819465fa1797f6ccacf9d494aaaff46fa3eac73ae63ffbdfd8267  file1.txt
```
```bash
cat file2hash
```
```text
2558ba9a4cad1e69804ce03aa2a029526179a91a5e38cb723320e83af9ca017b  file2.txt
```
I used the `cat` command again to display the hash values in `file1hash` and `file2hash`.

```bash
cmp file1hash file2hash
```
```text
file1hash file2hash differ: char 1, line 1
```
The output shows that the hashes differ at the first character in the first line. This indicates that they are different.

--- 

## Summary

In this activity I again used linux commands to compute hashes using `sha256sum`. I displayed hashes using the `cat` command and I compared hashes using the `cmp` command. These are all valuable tools that I can use to validate data integrity.
