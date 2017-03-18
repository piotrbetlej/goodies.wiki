server.sh  
  
    # Create virtual TTY and listen to incoming connections  
    socat tcp-l:1234,reuseaddr,fork pty,link=/dev/vmodem &  
    # Run PPP protocol, assign IP's
    pppd /dev/vmodem 115200 10.0.0.1:10.0.0.2 defaultroute  
  
client.sh  
  
    # Create Pseudo-Terminal and conenct to IP:Port
    socat pty,link=/dev/modem tcp:192.168.0.26:1234 &
    # Run PPP, assign IP's
    pppd /dev/vmodem 115200 10.0.0.2:10.0.0.1 defaultroute  
