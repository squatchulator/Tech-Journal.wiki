### Lab 2.1 - Port Scanning

### What is /dev/tcp?
[More about /dev](https://lyngvaer.no/log/writing-pseudo-device-driver)

This is a special file in Linux that allows bash to open a tcp connection using the ‘thehostip’ and ‘thetcpport’ fields as parameters for the connection. Files stored in /dev are considered pseudo-device files, which essentially act as drivers without the need for any physical hardware.

### nmap Usage
- Default scan
  - `sudo nmap [ip address]`
- Single-port scan
  - `sudo nmap [ip address] -p [port]`
- Limited scan
  - `sudo nmap -Pn [ip address] -p [port]`



> portscanner.sh (also accessable [here](https://github.com/squatchulator/SEC-335/blob/master/Week%202/portscanner.sh))
```
#!/bin/bash

# Original script sourced from SEC-335 at Champlain College.
# Knowledge on passing parameters: https://stackoverflow.com/questions/18568706/check-number-of-arguments-passed-to-a-bash-script 
# Knowledge on validating parameters: https://linuxize.com/post/bash-check-if-file-exists/ 

hostfile=$1
portfile=$2
# Checks to see if the two parameters are included when running.
if [ "$#" -ne 2 ]; then
  echo "Incorrect parameters! Usage: $0 <hostfile> <portfile>"
  exit 1
fi

# Checks to see if the hostfile included as a parameter exists
if [ ! -f "$hostfile" ]; then
  echo "The hostfile $hostfile does not exist."
  exit 1
fi
# Checks to see if the portfile included as a parameter exists
if [ ! -f "$portfile" ]; then
  echo "The portfile $portfile does not exist."
  exit 1
fi
echo "host:port"
# Host:port scanner. Performs a port scan for every port on every host.
for host in $(cat $hostfile); do
  for port in $(cat $portfile); do
    timeout .1 bash -c "echo >/dev/tcp/$host/$port" 2>/dev/null &&
      echo "$host:$port"
  done
done
```