# Overview

_**Korrostop4.0**_ provides a console that is also known from other operating systems. The console can be reached via the "virtual serial interface" via USB. The operating system is based on FreeRTOS. Help written for other operating systems should not be used, even if the commands are identical. The console is an important tool for problem solving and data viewing. After connecting to the console, you will be asked to log in. The login data are on the enclosed sheet.


There is also a file system, but without subdirectories. There are drive letters `c` for the system and `s` for the SD card.

With `help` you get help on the available commands and their parameters.


Command|Parameter|Descrition
-|-|-
help | | Print the list of registered commands
free | [-hcs] [-r integer] [-d integer] | print free memory
run | [-m <expr/hsp>] [-f filename] |evaluate expressions
rest| [-r integer] [-d integer] [-s string] [-e string] urlstring [urlstring]...|REST service call (press key to abort between calls)
cmd| [-q] filename [filename]...| run batch file
version| |  version information
serialnumber| |  serialnumber (formated MAC address)
prompt| [-csl] [STRING]|  change console prompt
pwd| | print working drive
dir|  [-b] [-s <name/len/date>] [<c:/s:>]|  Print the list of files
del|  filename [filename]...|  Delete file
copy|  [-n] filename filename|  Copy file
ren|  filename filename|  Rename file
dump|  filename [filename]... [-w int]|  Dump binary file in hex format
type|  filename [filename]...|  Print one or more text files.
cat|  [-c] [filename]...|  Concatenate files (or create file)
tasks| |  Print list of tasks
net| [-cwusk]|  network and components - status and infos
cls| |  Clear console screen
restart| |  Restart device
datetime|  [-s YYY/MM/DD hh:mm:ss] |   Get or set date and time
exit| Exit console
update| [-cdi] [-s URL] [-p PATH] [-o number]|  check, download and/or install update for this device
cfg|  [-s]|  manage configuration

# Details

### `help`

Print the list of registered commands

### `free` [-hcs] [-r integer] [-d integer]

  print free memory

  -r, --repeat=integer  repeat the free call 'c' times (if 0 then endless)

  -d, --delay=integer  wait between free calls in second (form 1 to 600 second)

  -h, --heap  free heap memory

  -c, --system  free system drive memory

  -s, --cdcard  free cd card memory

### `run` [-m <expr|hsp>] [-f filename]

  evaluate expressions

  -m, --mode=<expr|hsp>  expression parsing mode

  -f, --file=filename  filename (for mode hsp only)


### `rest`  [-r integer] [-d integer] [-s string] [-e string] urlstring [urlstring]...

  REST service call (press key to abort between calls)

  -r, --repeat=integer  repeat the rest call 'c' times (if 0 then endless)

  -d, --delay=integer  wait between rest calls in second (form 1 to 600 second)

  -s, --sdelim=string  text output before data

  -e, --edelim=string  text output after data
     urlstring  service to call

### `cmd`  [-q] filename [filename]...

  run batch file

   filename  filename

   -q, --quiet  no other output (only command output)

### `version`

  version information

### `serialnumber`

  serialnumber (formated MAC address)

### `prompt`  [-csl] [STRING]

  change console prompt

   -c, --clear  clear the prompt setting (set to factory default)

   -s, --save  save the current setting (if prompt is changed at the same time, it will be saved immediately
   -l, --load  load stored values (only when prompt is changed and not saved)


### `pwd`

  print working drive

### `dir`  [-b] [-s <name|len|date>] [<c:|s:>]

  Print the list of files

  -s, --sort=<name|len|date>  sort by name, len or date

   -b, --basic  basic format (file name only)
       <c:|s:>  drive for directory list

### `del`  filename [filename]...

  Delete file

  filename  filename to delete

### `copy`  [-n] filename filename

  Copy file

  filename  filename

  -n, --nooverwrite  do not overwrite existing file

### `ren`  filename filename

  Rename file

  filename  filename

### `dump`  filename [filename]... [-w int]

  Dump binary file in hex format

  filename  filename

  -w, --width=int  number of bytes per line

### `type`  filename [filename]...

  Print one or more text files.

  filename  filename

### `cat`  [-c] [filename]...

  Concatenate files (or create file)

  filename  filename
  -c, --console  console 
input to file

### `tasks`

  Print list of tasks

### `net`  [-cwusk]

  network and components - status and infos

  -c, --config  list net configurations

  -w, --web  list all webserver settings

  -u, --uris  list all registered uris

  -s, --scan  WiFi scan

  -k, --kill  stop NET

### `cls`

  Clear console screen

### `restart`

  Restart device


### `datetime`  [-s YYY/MM/DD hh:mm:ss]

  Get or set date and time

  -s, --set=YYY/MM/DD hh:mm:ss  set date and time (YYYY/MM/DD-hh:mm:ss)

### `exit`

  Exit console

### `update`  [-cdi] [-s URL] [-p PATH] [-o number]

  check, download and/or install update for this device

  -s, --server=URL  web server, eg "www.easymetal.com"

  -p, --path=PATH  web path, eg "/sw/ks40/"

  -o, --port=number  web server port, eg 80

   -c, --check  print versions installed on sd card and on web server

  -d, --download  download internet version to sd card

  -i, --install  install from sdcard

### `cfg`  [-s]

  manage configuration

  -s, --sensor  calibrate sensors