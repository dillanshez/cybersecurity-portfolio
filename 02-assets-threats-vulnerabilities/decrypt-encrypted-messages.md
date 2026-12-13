# Decrypt an Encrypted Message

## Project Description

In this scenario, all of the files in my home directory have been encrypted. I'll need to use Linux commands to break the Caesar cipher and decrypt the files so that I can read the hidden messages they contain.

---

## Task 1: Read the contents of the file

In this task, I need to explore the contents of my home directory and read the contents of a file to get further instructions.

```bash
ls
```
```text
Q1.encrypted  README.txt  caesar
```

`ls` lists the files and directories in my current location. It showed an encrypted file, a README and a `caesar` subdirectory.

```bash
cat README.txt
```
```text
All of your data has been encrypted. To recover your data, you will need to solve a cipher. To get started look for a hidden file in the caesar subdirectory.
```

`cat` displays a file's contents in the terminal. The README told me the next clue was a hidden file in the `caesar` directory.

---

## Task 2: Find a hidden file

```bash
cd caesar
ls -a
```
```text
.  ..  .leftShift3
```

`cd` moved me into the `caesar` directory. A normal `ls` doesn't show hidden files: in Linux, any file whose name starts with a `.` is hidden. The `-a` option shows **all** files, which revealed `.leftShift3`.

```bash
cat .leftShift3
```
```text
Lq rughu wr uhfryhu brxu ilohv brx zloo qhhg wr hqwhu wkh iroorzlqj frppdqg:

rshqvvo dhv-256-fef -sengi2 -d -g -lq T1.hqfubswhg -rxw T1.uhfryhuhg -n hwwxeuxwh
```

The file contents were scrambled with a Caesar cipher, which replaces each letter with one a fixed number of places along the alphabet. The file name `leftShift3` hinted that every letter had been shifted by 3.

```bash
cat .leftShift3 | tr "d-za-cD-ZA-C" "a-zA-Z"
```
```text
In order to recover your files you will need to enter the following command:

openssl aes-256-cbc -pbkdf2 -a -d -in Q1.encrypted -out Q1.recovered -k ettubrute
```

The pipe `|` sends the output of `cat` into the `tr` (translate) command. `tr` swaps each character in the first set for the matching character in the second set. Mapping `d-z` then `a-c` onto `a-z` shifts every letter back by 3 (d→a, e→b … a→x), which reverses the cipher. Including the uppercase ranges does the same for capital letters.

---

## Task 3: Decrypt a file

```bash
cd ~
openssl aes-256-cbc -pbkdf2 -a -d -in Q1.encrypted -out Q1.recovered -k ettubrute
```

`cd ~` returned me to my home directory, where the encrypted file is. `openssl` is a cryptography tool. This command decrypts (`-d`) `Q1.encrypted` using the AES-256 algorithm and the recovered key `ettubrute`, then saves the result as `Q1.recovered`.

```bash
ls
```
```text
Q1.encrypted  Q1.recovered  README.txt  caesar
```

```bash
cat Q1.recovered
```
```text
If you are able to read this, then you have successfully decrypted the classic cipher text. You recovered the encryption key that was used to encrypt this file. Great work!
```

Listing the directory confirmed that the new `Q1.recovered` file had been created, and `cat` showed the decrypted message.

---

## Summary

In this activity I used Linux commands to find a hidden file, break a Caesar cipher and decrypt an encrypted file. I used `ls -a` to reveal hidden files, piped output into `tr` to shift the letters back and recover the key, and used `openssl` to decrypt the file with AES-256. This showed me how a weak classic cipher can expose the key protecting much stronger encryption.