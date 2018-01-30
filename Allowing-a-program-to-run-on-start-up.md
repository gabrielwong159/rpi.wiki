Open `/etc/rc.local` with any text editor.

If you scroll down, you should see that the last line is `exit 0`.  
Place any commands you would like to execute before this line.  
If you have a script that runs on an infinite loop, add a `&` at the end of the line.

```
sudo python /home/pi/script1.py &
sudo python /home/pi/script2.py &

exit 0
```