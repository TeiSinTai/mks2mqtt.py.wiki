Tests for printer and Cura interaction suggests, that 8080 is for G-code, and 80 is for file upload. And Cura doesn't have port configuration, so it's all or nothing deal.
Thus we need to emulate both, either as two part proxy, or through Nginx reverse proxy (or some other reverse proxy). Another option is using DNAT.

Otherwise, Cura happily connects through proxy for pronter control, and when additional 80 proxy is brought online, it uploads and start print job.

On the other hand, it means that all commands on main channel (port 8080) are live (and not a part of a file being uploaded), so we can simplify their analysis without creating 
"file being uploaded, ignore all commands except upload end" flag.

On connection Cura requests file list (M20).

While idle, Cura spams M105 and M997.

After uploading file, it sends M23 filename, M24, M20.

While printing, it spams M105, M997, M994, M992, M27.