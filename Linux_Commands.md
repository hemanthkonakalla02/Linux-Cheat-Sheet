1]Explain What is Linux ?

    ->Linux is a kernel that manages hardware and system resources,when combined with tools,libraries and utilities like GUI it forms a complete operating system
    called as linux distribution
    ->Linux is free and open source
    ->Most of the real world applications runs on linux servers



    1]touch                         : is used to create a blank new file
    2]touch fileName{1..4}.txt      : creates multiple blank new files at a time
    3]ls                            : view the contents of directory
    4]ls -a                         : will show all the files and directories along with the hidden files and directories
    5]ll -a                         : long list all the files and directories along with the hidden files and directories with thier permissions,last modified                                           date and time
    6]ll                            : long list all the files and directories with thier permissions,last modified date and time
    7]ls -r                         : will reverse the order of files and directories
    8]ll -R                         : will list all the sub-directories recursively
    9]pwd                           : shows current working directory
    10]cd                           : change directory
    11]cd ..                        : To come out of the directory
    12]mkdir                        : makes new directory
    13]mv                           : moves files/rename files
    14]cp                           : copy files
    15]cp -r                        : copy directories
    16]rm                           : remove files
    17]rmdir                        : removes empty directory,if the directory contains data then it will shows the error,if i want to remove the directory which                                        is containing data then i need to use rm -rf directoryname
    18]cat                          : list the content of file to teriminal 
    19]cat > fileName               : creates a new file and we can write data into the file
    20]cat >> fileName              : updates the content of a file
    21]clear                        : clears the teriminal window
    22]history                      : shows all the commands that we executed till now,includes the history command
    23]echo                         : prints text to teriminal and it is commonly used with redirections to write data into files
    24]less                         : is used to open the file contents page wise with scroll up/down support
    25]more                         : is used to open the file contents page wise with scroll down support
    26]man                          : show manual of linux commands
    27]sudo -i                      : enables you to perform task that requires admistrative or root permissions
    28]top                          : shows real time running processes /cpu and memory usage
    29]tar                          : is used to archieve multiple files into a tar ball
    30]grep                         : used for searching words in specific files
    31]head                         : view first 10 lines of any text file            or head -6 fileName
    32]tail                         : view last 10 lines of any text file             or tail -2 fileName
    33]diff                         : compares the content of 2 files line by line
    34]kill                         : used to kill unresponsive program
    35]find                         : search files and directories
    36]cal                          : shows calendar
    37]vim                          : opens vim editor and if i press "i" it will be in the insert mode after typing the data in file if i want to save it then i                                        press esc :wq  ,after opening the editor if i want to quit :q!
    38]sort                         : is a command line utility for sorting lines of text files
    39]df -h                        : info about system disk in human readable format
    40]du -h  / du -sh *            : checks how much space a file or directory takes in human readable format 
    41]zip                          : To compress the files into zip archieve
    42]unzip                        : Extract the zipped files from zip archieve
    43]dnf                          : is a command line tool for interaction with packaing system
    44]sudo dnf list                : shows the list of installed packages
    45]sudo dnf install java        : install java packages
    46]sudo dnf remove java         : remove the java packages
    47]alias                        : creates a custom shortcut to represent a command
    48]w                            : it shows who is logged in and what they are running.
    49]logname                      : shows login username
    50]uname -a                     : shows detailed information about out linux system
    51]uname -r                     : shows kernel version
    52]uname -m                     : shows system is 32/64 bit
    53]whereis                      : in linux is used to locate binary,sourcecode and manual page files for a specified program/command
    54]whatis                       : is used to get one line man page description
    55]sudo useradd userName        : creates new user
    56]cut -d: -f1 /etc/passwd      : display created users
    57]sudo userdel -r username     : deletes the user
    58]sudo passwd username         : sets password for the user
    59]whoami                       : prints current user
    60]uptime                       : prints how much time the machine is up,plus the load average
    61]free -h                      : shows memory usage
    62]ping                         : To check connectivity status to a server
    63]chmod                        : To change permissions for files and directories
    64]chown                        : To change ownership of files and directories
    65]sudo groupadd groupName      : creates new group
    66]sudo getent group groupName  : To check group exists or not
    67]sudo usermod -aG groupName username  : add user to a group
    68]sudo groupdel groupName      : deletes the group
    69]sudo updatedb,locate         : locate files and directories
    70]ifconfig                     : prints ip address
    71]ip a                         : prints ip address but shortest print
    72]systemctl poweroff           : poweroff the machine
    73]systemctl reboot             : reboot the machine
    74]scp                          : securely copy files between linux systems
    75]ssh                          : Connect to remote linux servers
    76]env                          : print environment variables
    77]export                       : To set environment variables
    78]netstat -tulnp               : used To check open ports
    79]ps                           : process listing
    80]curl                         : To test Rest API's
    81]java -jar app.jar            : To run jar in linux
    82]tail -f app.log              : To monitor logs
    83]tail -f app.log | grep Error : To monitor live errors 
    84]ps -ef | grep java | grep -v grep           : To find java processes
    85]nohup java -jar bank.jar > app.log 2>&1 & :Run bank.jar, keep it alive after I log out, write all output and errors to app.log, and give the terminal back."
    86]kill -15 PID                 : Gracefull shutdown
    87]kill -9 PID                  : force shutdown
    88]wc -l chinni.txt             : count Lines 
    89]grep -io "this" chinni.txt | wc -l  : count "this" even it is duplicated in single line
    90]grep -i "this" chinni.txt      : ignore case sensitive
    91]grep -n "this" chinni.txt      : show line numbers


    1. How do you check application logs in real time ?
        
        tail -f app.log , 
        To watch only errors: tail -f app.log | grep -i error,
        To see the last 200 lines first: tail -n 200 -f app.log.
    
    
    2. How do you search for an exception in a large log file ?
    
        grep -i -A 5 "exception" app.log (shows 5 lines after each match). Add -n for line numbers and -c to count matches
    
        -A stands for after [5 Lines after each match]
        -B stands for before [5 Lines before each match]
        -C stands for context [5 Lines before and after each match]
    
    
    3. How do you run a Spring Boot jar so it keeps running after you log out?
        
        nohup java -jar app.jar > app.log 2>&1 &. Be ready to explain each part. 
        Then add that in production you would use a systemd service instead, because it restarts on crash and starts on reboot.
    
    
    4. The port 8080 is already in use. What do you do?
        
       "Find it with sudo ss -tulnp | grep 8080. If there's no output, the port is free. If there is output, confirm the process with ps -ef | grep <PID>, 
       stop it with kill -15 <PID>, use kill -9 only if needed, or start the app on another port with --server.port=8081."
    
    
    
    5. What is the difference between kill -15 and kill -9?
    
        -15 (SIGTERM) asks the process to shut down gracefully, so Spring Boot can finish requests and close connections. 
        -9 (SIGKILL) kills instantly with no cleanup. Always try -15 first.
    
    
    6. What does chmod 755 mean?
    
        Owner (RWX)7, Group(RX)5, Other(RX)5 "Each digit is read 4 + write 2 + execute 1. 7 = rwx, 5 = r-x."
    
    
    
    7. The server disk is full. How do you find the cause?
        
        df -h to find the full filesystem, du -sh * | sort -rh | head to find the biggest folders, then drill down.
        Usually it's old logs. Clear them with gzip or by emptying the file (> app.log) instead of rm while the app is running.
    
    
    
    8. The application is slow on the server. How do you investigate?
        
        "I check in order: top for CPU and which process is using it, free -h for memory, df -h for disk, then the app.logs for errors. 
        For Java specifically, I run jps to get the PID, then jstack <PID> for a thread dump to spot blocked threads or deadlocks, 
        and jstat -gc <PID> or a heap dump if memory looks wrong. I also search the logs for OutOfMemoryError."
    
    9. How do you check CPU, memory, and running Java processes?
    
        top  for CPU and memory, free -h for RAM, ps -ef | grep java or jps for Java processes, and uptime for load average.
    
    10. How do you copy a file to a remote server, and how do you test an API from the terminal?
        
        Copy with scp app.jar user@host:/path/. Connect with ssh user@host. Test an API with curl -X GET http://localhost:8080/api/users, 
        
        or with a POST: curl -X POST -H "Content-Type: application/json" -d '{"name":"abc"}' http://localhost:8080/api/users.
