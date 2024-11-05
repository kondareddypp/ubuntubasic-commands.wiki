Welcome to the ubuntubasic-commands wiki
My name is Kondareddy.L
Today, I learned the following list of commands on Ubuntu 24.04 LTS (GNU/Linux 4.4.0-19041-Microsoft x86_64):
Here are the different types of commands you might use in the Ubuntu terminal, categorized for better understanding:

1. File and Directory Management:
Listing and Navigating:

ls: List directory contents.

cd: Change directory.

pwd: Print working directory.

tree: Display directories as trees (requires installation).

Creating and Removing:

mkdir: Create a new directory.

rmdir: Remove an empty directory.

rm: Remove files or directories.

touch: Create an empty file or update the timestamp of an existing file.

Copying and Moving:

cp: Copy files or directories.

mv: Move or rename files or directories.

2. System Information and Management:
System Information:

uname -a: Display all system information.

lscpu: Display CPU architecture information.

lsblk: List information about block devices.

df -h: Display disk space usage in a human-readable format.

free -m: Show memory usage in megabytes.

Process Management:

top: Display all running processes.

htop: Interactive process viewer (requires installation).

ps aux: List running processes.

kill: Terminate a process by PID.

3. Text Processing:
File Viewing and Editing:

cat: Concatenate and display file content.

more/less: View file content page by page.

nano: Text editor for editing files.

vim: Advanced text editor (requires knowledge of Vim commands).

Searching and Manipulating:

grep: Search text using patterns.

awk: Pattern scanning and processing language.

sed: Stream editor for filtering and transforming text.

4. Network Management:
Connectivity:

ping: Check network connectivity to a host.

curl: Transfer data from or to a server using various protocols.

wget: Non-interactive network downloader.

Network Configuration:

ifconfig: Configure network interfaces.

ip a: Show IP addresses and network interfaces.

netstat: Print network connections, routing tables, interface statistics, etc.

5. Package Management:
APT Package Management:

apt update: Update the package lists.

apt upgrade: Upgrade all the packages.

apt install: Install new packages.

apt remove: Remove installed packages.

Snap Package Management:

snap find: Find snaps in the Snap store.

snap install: Install a snap package.

snap remove: Remove a snap package.

6. User and Permission Management:
User Management:

adduser: Add a new user.

deluser: Delete a user.

usermod: Modify a user account.

Permissions and Ownership:

chmod: Change file permissions.

chown: Change file owner and group.

sudo: Execute a command as another user, usually root.

7. Disk and File System Management:
Disk Usage:

du: Estimate file and directory space usage.

df: Report file system disk space usage.

File System Check:

fsck