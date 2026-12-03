# Day 03 – Linux Commands Practice

## Task
Today’s goal is to **build your Linux command confidence**.

You will create a cheat sheet of commands focused on:
- Process management
- File system
- Networking troubleshooting

This is the command toolkit you will reuse for years.

---

## Expected Output
- Process management
1. ps - Displays all currently running process.
<img width="362" height="112" alt="image" src="https://github.com/user-attachments/assets/0bfaffd1-c432-4d62-ac9a-383e6c2a7fda" />

2. ps -ef - Displays all processes with detailed full format
<img width="1592" height="227" alt="image" src="https://github.com/user-attachments/assets/2ca4173d-c3c4-479f-a1cf-9e3225bef6da" />

3. ps aux - Display processes with cpu and memory usage.
<img width="1377" height="205" alt="image" src="https://github.com/user-attachments/assets/8bea7cb8-ed0e-469b-9332-da085e6c9ef5" />

4. top - shows continuously updated memory,cpu and process information
<img width="1372" height="401" alt="image" src="https://github.com/user-attachments/assets/405475c8-5551-4e3d-8868-92ebbf275254" />
q	Quit
k	Kill a process
P	Sort by CPU
M	Sort by memory
1	Show individual CPU cores

6. htop - interactive process monitoring,provies better UI than top.
<img width="1452" height="507" alt="image" src="https://github.com/user-attachments/assets/5e90816f-48c5-48d5-8087-f6d90c8e40cd" />

7. pgrep - find process by name
<img width="460" height="90" alt="image" src="https://github.com/user-attachments/assets/4d6a9f94-cb6d-4ff5-bc13-65da3d6bfeda" />
 
8. pstree -p - Displays processes with id in a hierarchical tree like structure.
<img width="901" height="467" alt="image" src="https://github.com/user-attachments/assets/f9d04936-d409-459c-829e-5de2135efd14" />

9. kill -9 pid - forcefull termination of a process.
10. killall firefox - kill all processes related to firefox

11. sleep 300 & - Run process in the background 
<img width="482" height="56" alt="image" src="https://github.com/user-attachments/assets/b447ff8b-2ebb-4834-bf42-ed034cf9355d" />

12. jobs - display background jobs associated with current shell
<img width="571" height="71" alt="image" src="https://github.com/user-attachments/assets/9f57a0dd-3b6a-460b-80e7-17a68cda071f" />

13. fg - Bring process to foreground
14. bg - Resume process in background ( ctrl + z - suspend forground process first)
15. nohup - Run process even if terminal closes. this ignores terminal hangup calls.
    nohup python vaibhav.py &

16. nice - start process with priority.
nice -n 10 python vaibhav.py  
Nice value range:
- -20 Highest priority to 19 Lowest priority

17. renice - change existing process priority.
renice 10 -p 1234

18. free -h - displays memory usage
<img width="967" height="102" alt="image" src="https://github.com/user-attachments/assets/939fe3be-a951-4e1f-9ad2-c28494a66b4d" />

19. vmstat - display system performance statistics.
20. uptime - shows system uptime and load average
21. lsof -p 1234 - shows files opened by process 1234
22. lsof -i :8080 - find process using port no. 8080


- File System

1. cat > file1.txt - Enter file contenct, ctrl + D and save
2. cat >> file1.txt - Append content
   
3. ls - list files and directories.
``` Command	Purpose
ls	List files
ls -l	Detailed listing
ls -a	Show hidden files
ls -lh	Human-readable file sizes
ls -lt	Sort by modification time
ls -R	List recursively
```

4. mkdir -p devops/vaibhav/notes - creates nested directories, create parent if not exists
5. echo "Learning devops" > file1.txt - add content into file. (>> append)

6. rm -r devops - removes directory and its contenct ( -rf forcefully delete,remvoes without confirmation)
7. head -n 5 file1.txt - displays first lines
8. tail -n 5 file1.txt - displays last lines
9. less application.log - view large files
10. more application.log - view long files page by page
11. find /home -name "*.log" - find files by name
12. find /home -type d (directory) -type -f(files)
    
13. grep "vaibhav" file1.txt - search text inside file 
```
Command	Purpose
grep "error" file.txt	Search text
grep -i "error" file.txt	Ignore case
grep -n "error" file.txt	Show line numbers
grep -r "error" /var/log	Recursive search
grep -v "error" file.txt	Show non-matching lines
```
14. df -h - disk free space
<img width="902" height="287" alt="image" src="https://github.com/user-attachments/assets/08535374-f731-4c3a-8ce3-56c79c0efa8d" />

15. du -h - directory usage
<img width="382" height="122" alt="image" src="https://github.com/user-attachments/assets/c50cb2fc-76a3-4411-9d26-742b41e34a84" />

16. file script.sh - identifies the file type
17. stat script.sh - file information
```
8. Additional Important Commands
Command	Purpose	Example
ln    	Create links	ln -s file.txt link.txt
which	   Find executable path	which python3
whereis	   Locate binary and related files	whereis nginx
basename	   Extract filename	basename /home/file.txt
dirname   	Extract directory path	dirname /home/file.txt
wc	    Count lines, words, characters	wc -l file.txt
sort	    Sort file contents	sort file.txt
uniq	   Remove adjacent duplicate lines	sort file.txt \| uniq
cut	   Extract columns or fields	cut -d: -f1 /etc/passwd
tar	   Archive files	tar -cvf backup.tar devops/
gzip	   Compress files	gzip file.txt
gunzip	   Decompress gzip files	gunzip file.txt.gz
```

```
Directory	Purpose
/	Root directory
/home	User home directories
/root	Root user's home
/etc	Configuration files
/var	Variable data and logs
/var/log	System and application logs
/tmp	Temporary files
/bin	Essential user commands
/sbin	System administration commands
/usr	User applications and utilities
/opt	Optional third-party software
/dev	Device files
/proc	Process and kernel information
/boot	Boot-related files
/mnt	Temporary mount points
```

---

## Guidelines
Follow these rules while creating your cheat sheet:

- Include **at least 20 commands** with one‑line usage notes
- Add **3 networking commands** (`ping`, `ip addr`, `dig`, `curl`, etc.)
- Group commands by category
- Keep it concise and readable

---

## Resources
You may refer to:

- Linux `man` pages
- Your class notes
- Reliable Linux command references

Don’t copy long lists. Focus on commands you understand.

---

## Why This Matters for DevOps
Real production issues are solved at the command line.

The faster you can inspect logs and network issues, the faster you can:
- Restore service
- Reduce downtime
- Gain trust as an operator

---

## Submission
1. Fork this `90DaysOfDevOps` repository  
2. Navigate to the `2026/day-03/` folder  
3. Add your `linux-commands-cheatsheet.md` file  
4. Commit and push your changes to your fork  

---


