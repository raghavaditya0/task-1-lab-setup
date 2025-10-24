# Linux Cheat Sheet (Basics)

## File navigation
pwd                # show current directory
ls -la             # list files (detailed)
cd /path/to/dir    # change directory

## File & permissions
cp source dest
mv file /path
rm -r folder
chmod 755 file
chown user:group file

## Package & system (Debian/Ubuntu/Kali)
sudo apt update && sudo apt upgrade -y
sudo apt install <package-name>

## Networking
ip a                # show interfaces
ping 8.8.8.8
netstat -tulpn
traceroute example.com

## Useful tools / commands used in lab
nmap -sS -sV -O 192.168.56.101 -oN nmap_scan.txt
sudo tcpdump -i eth0 -w capture.pcap
sudo wireshark &

# Notes
Replace IPs and interface names according to your VM network (e.g., vboxnet0 or eth0).

