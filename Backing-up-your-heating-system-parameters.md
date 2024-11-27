### Attention: This is method may corrupt your heating system, please read these instructions carefully!

BSB-LAN provides the URL-command `/JB` with which you can download a complete JSON structure of all the writeable parameters of your heating system (it doesn't make sense to dump read-only parameters because you can't write them back. Use URL-command `/0-11000` if you want an overview of all parameters in your system).  
Therefore, in order to store all parameters, you may use `curl` to download and store your system's status in a file named `backup.json`:  
`curl 'http://bsb-lan.local/JB' --output backup.json`  

To restore these settings at any point, you can then use BSB-LAN's `/JS` URL-command to set parameters based on a JSON structure (the same that `/JB` sends you). Again, we use `curl` for that purpose and store the return status in the file `restore.json`:  
`curl -X POST -H "Content-Type: application/json" -d @backup.json 'http://bsb-lan.local/JS' --output restore.json`  
