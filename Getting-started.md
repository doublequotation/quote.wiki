**Thank you for reading the docs! It takes so long to write this so thank you for taking the time to read it.** Nospin is a simple filesystem designed to make the cloud more accessible. Nospin allows you to synchronize all of your devices file systems into one. Here is an example:

Lets say Marvin has a computer for work and a computer for home as a lot people do. Well one day Marvin forgot his work computer at work (Ooh No). With Nospin All Marvin has to do is open his home computers terminal and grab all files he needs from Nospin to continue his work from home.

## Nospin usage

So far Nospin has your basic options for any filesystem, read, write, and delete. To get started using Nospin first install the latest version from the github releases. Once you downloaded the zip file that should have a name that looks similar to _nospin-1.1.0.zip_. Extract that file and install the binary file to your computer currently Nospin only supports Mac and Unix based operating systems.

To make sure nospin is working on your computer run:
```bash
nospin
```
It should return something that looks like this:
```
Usage:
nospin COMMAND
commands:
    -auth string                   Generates user with passed in email.
    -put, -p string [-o string]    Put file with path of -o option or with passed in path.
    -get, -g string                Get file with path.
    -del, -D string                Delete file with path.
    -user, -u                      Prints information about current user.
```
Before you start uploading stuff you will need to register a user. You can do this with the following:
```bash
nospin -auth marvin@example.com
```
General rule of thumb is when making a nospin user always use your primary email address as the username. The auth command will return your public key and your email.

To test to make sure the user was created successfully you can run:
```bash
nospin -user
```
This should return your public key and email.

### File methods

Nospin works off tries to duplicate your original file structure across all the cloud. So when uploading a file pass in a relative file path and nospin will use that path as the path to the file.

For example:

Lets say you have the following directory structure:
```
example_dir
├── Documents
│  └── Essay.txt
└─── Pictures
   └── family_christmas_2019.jpeg
```
Let's say you want to upload Essay.txt to Nospin and you're currently in the example_dir directory. Well all you have to do is:
```bash
nospin -put marvin@example.com/Documents/Essay.txt
```
This will upload the file to Nospin with the name _Documents/Essay.txt_. If you wanted to do a custom file name for when its uploaded just include a -o flag. For example you can do:
```bash
nospin -put marvin@example.com/Documents/Essay.txt -o essay.md
```
This will upload the file _Documents/Essay.txt_ as _essay.md_.

To get a file you can just do that same thing as put except with -get.
```bash
nospin -get marvin@example.com/essay.md
```
The get method will print out the contents of that file to the console. If you don't want this to happen and instead you want to write the contents to a file just do the following:
```bash
nospin -get marvin@example.com/essay.md > newFile.md
```
This will write the contents of the _essay.md_ in nospin to the file _newFile.md_ on your local computer.

You can also get a folder with the following.
```bash
nospin -get marvin@example.com/someFolder/
```
This will return the names of the files in the folder _someFolder_ on Nospin.

To delete a file is really simple all you have to know is the name of the file you want to delete.
```bash
nospin -del marvin@example.com/essay.md
```
This will delete the file at the path specified on nospin.