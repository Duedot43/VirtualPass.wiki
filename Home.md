Welcome to the HallPassProj wiki!

1. Setup the QR codes:
        First, you need to look at example.link to get a template on what your links should look like. Then you need to make a unique QR code for every room in your building containing a unique page=# which will be registered to the room number upon the first scan and stored in the servers registred_qrid folder along with the registered room number.

2. Setup server:
        It is possible to use the built-in web server of PHP just issue the command 'php -S <public IP>:8080 -t <path the src dir>' then it should be running!
The dependencies that are needed are listed in the dependencies file. install these packages using your distro's package manager.
