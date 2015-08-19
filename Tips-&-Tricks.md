You can add X11 forwarding capabilities to your SSH session by using one of the following commands:

```
$ ssh -X user@host
$ ssh -Y user@host
```

The X flag allows **"untrusted"** X11 forwarding meaning if the remote server has permission (through configuration files, see man(ssh) for more) to forward to your local X11 server display, it will show all displays run from the command line to your local X11 server.

The Y flag gives **explicit trust** to the remote server no matter the configuration; use with caution.

Once logged into the remote server, for example, png images can be displayed like so:

`$ display image.png`

Which will cause an X11 window to open on your computer to display the image.