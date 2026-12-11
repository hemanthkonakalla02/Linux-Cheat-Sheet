1]Explain What is Linux ?

    ->Linux is a kernel that manages hardware and system resources,When combined with tools,libraries and utilities like GUI it forms a complete operating system
    called as Linux distribution
    ->Linux is free and open source
    ->Most of the real world applications runs on Linux servers.


    Linux Commands:-
    ================
    
    1]touch                    : is used to create a blank new file
    2]touch fileName{1..4}.txt : is used to create multiple blank new files at a time
    3]ls                       : View contents of directory
    4]ll                       : long list all the files and directories with thier permissions and last modified date and time
    5]ll -a                    : long list all the files and directories along with the hidden files and directories with thier permissions and last modified date and time
    6]ls -a                    : shows all the files and directories along with the hidden files and directories
    7]ls -r                    : is used to reverse the order of files and directories
    8]ll -R                    : will list all the sub-directories recursively
    9]pwd                      : shows current working directory
    10]cd                      : change directory
    11]cd ..                   : To come out of the directory
    12]mkdir                   : makes new directory
    13]mv                      : move files/rename files
    14]cp                      : copy files
    15]cp -r                   : copy directories
    16]rm                      : remove files
    17]rmdir                   : remove empty directory,if i use this on directory containing data then this will say directory is not empty ,To remove the directory
                                 Which is containing data then i need to use command like rm -rf directoryName.
    18]cat                     : list the content of file to teriminal
    19]cat > fileName          : creates a new file and we can write data into a file
    20]cat >> fileName         : updates file content,without overriding the existing content
    21]clear                   : clears teriminal window
    22]history                 : shows all the commands that we executed till now,including the history command
    23]echo                    : prints text to teriminal and is commonly used with re-directions to write data into files
    24]less                    : is used to open the file contents page wise with scroll up/down support
    25]more                    : is used to open the file contents page wise with scroll down support
    26]man                     : show manuual of linux commands
    27]sudo -i                 : enables you to perform task that requires admistrative or root permissions
    28]top                     : shows real time running processes and cpu/memory usage
    29]tar                     : is used to archieve multiple files into a tar ball
    30]grep                    : is used for searching words in specific files
    31]head                    : view first 10 lines of any text file   head -15 app.log : shows first 15 lines of app.log file
    32]tail                    : view last 10 lines of any text file    tail -15 app.log : shows last 15 lines of app.log file
    33]diff                    : compares the content of 2 files line by line
    34]kill                    : used to kill the unresponsive program
    35]find                    : search files and directories
    36]cal                     : shows calendar
    37]vim                     : opens the vim editor,after opening the editor i will press "i" so it will be in the insert mode and i can type whatever the data i want
                                and press "esc" :wq to save the content into file,:q! to quit the vim editor
    38]sort                    : is a command line utility for sorting lines of text files
    39] df -h                  : info about system disk in human readable format
    40] du -h / du -sh *       : checks how much space a file or directory takes / gives one line summary for each file and directory
    41]zip                     : To compress your files into zip archieve
    42]unzip                   : To extract the zip files from zip archieve
    43]dnf                     : is a command line tool for interaction with packing system
    44]sudo dnf list           : shows the list of installed packages
    45]sudo dnf install java   : install java packages
    46]sudo dnf remove java    : remove java packages
    47]alias                   : is used to create a custom shortcut to represent a command.
    48]w                       : it shows who is logged in and what they are running
    49]logname                 : shows login username
    50]uname -a                : shows detailed information about our linux system
    51]uname -r                : shows kernel version
    52]uname -m                : shows system is 32/64 bit
    53]whereis                 : command in linux is used to locate binary,source code and manual page files for a specified program/command
    54]whatis                  : is used to get one line man page description
    55]sudo useradd userName   : creates a new user
    56]cut -d: -f1 /etc/passwd : display created users
    57]sudo passwd userName    : set password for the user
    58]sudo userdel -r userName: deletes the user
    59]whoami                  : prints current user
    60]uptime                  : shows how much time machine is up,plus the load average
    61]free -h                 : shows memory usage
    62]ping                    : To check connectivity status to a server
    63]chmod                   : To change permissions for files and directories
    64]chown                   : To change ownership for files and directories
    65]sudo groupadd groupName : creates a new group
    66]sudo usermod -aG groupname userName : add user to a group
    67]sudo getent group groupname : verify group exists or not
    68]sudo groupdel groupName     : deletes the group
    69]locate                      : locate files and directories  / if it is not locating the file or directory use {sudo updatedb}
    70]ifconfig                    : prints ip address
    71]ip a                        : prints ip address but shortest print
    72]systemctl poweroff          : poweroff the machine
    73]systemctl reboot            : reboot the machine
    74]scp                         : securely copy files between linux systems
    75]ssh                         : connect to remote linux servers
    76]env                         : prints environment variables
    77]export                      : To set environment variables
    78]ps                          : process listing
    79]curl                        : To test REST API's
    80]java -jar app.jar           : To run jar in Linux
    81]tail -f app.log             : To monitor logs and keeps printing new lines live
    82]tail -f app.log | grep -i "error" : To monitor Live errors
    83]ps -ef | grep "java"        : To find java processes
    84]nohup java -jar app.jar > app.log 2>&1 & : Runs app.jar ,keeps it alive after i logout ,writes the output and errors to app.log and gives the teriminal back
    85]sudo ss -tulnp | grep 8080 : To find open ports
    86]kill -15 PID                    : grace shutdown
    87]kill -9 PID                     : force kill
    88]wc -l                           : count lines
    89]grep -io "exception" app.log | wc -l : count how many times the word exception was thier
    90]grep -i "error" app.log | wc -l : count error lines
    
    
    1. How do you check application logs in real time ?
    
        ->tail -f app.log : shows last lines of app.log file and then keeps printing new lines live 
        ->tail -f app.log | grep -i "error" : To watch only errors
        ->tail -n 200 -f app.log : Prints last 200 lines of app.log
    
    
    
    2. How do you search for an exception in a large log file ?
    
        ->grep -i -A 5 "exception" app.log
    
        A: after (5 lines after each match)
        B: before(5 lines before each match)
        C: context(5 lines after and before  each match)
    
    3. How do you run a Spring Boot jar so it keeps running after you log out?
    
        ->nohup java -jar bank.jar > app.log 2>&1 &.
        In production I'd use a systemd service.
    
    
    4. The port 8080 is already in use. What do you do?
    
        ->sudo ss -tulnp | grep 8080 after executing this command if i get the output then i will confirm the process ps -ef | grep PID stops it using kill -15 PID or kill -9 PID
        or starts the app in different port by saying --server.port=8081 .
    
    
    5. What is the difference between kill -15 and kill -9?
    
        ->kill -15 PID  asks the process to shutdown gracefully,so springboot can finish requests and close the connections
        ->kill -9 PID will kill intantly with no clean up 
    
        ->I always prefer kill -15 PID
    
    6. What does chmod 755 mean?
    
        ->Owner(RWX),Group(RX),Other(RX)  , READ:4,WRITE:2,EXECUTE:1 {4+2+1=7}
        7:READ,WRITE,EXECUTE
        5:READ,EXECUTE
        5:READ,EXECUTE
    
    
    
    7. The server disk is full. How do you find the cause?
    
        ->df -h to find the full file system
        ->du -sh * | sort -rh | head to get the biggest folders and start drilling down
        The biggest folders are usually old application logs. I compress them with zip, or empty the file with > app.log if the app is running, instead of using rm
    
    
    
    8. The application is slow on the server. How do you investigate?
    
        ->I will investigate in order : top for CPU and which process is using it ,free -h for memory,df -h to get the info about system disk in human readable format
        and i will also check app.logs for errors,i also  search for OutOfMemoryError,for java specifically i run jps to get the PID.then jstack <PID> for a thread dump 
        to spot blocked threads or deadlocks
    
    
    9. How do you check CPU, memory, and running Java processes?
    
        ->top for CPU and memory,free -h for RAM,ps -ef | grep "java" for running java processes and uptime for load average
    
    
    10. How do you copy a file to a remote server, and how do you test an API from the terminal?

    ->scp bank.jar user@host:path 
    ->ssh to connect remote linux servers user@host
    ->To test REST API's from teriminal : curl API
