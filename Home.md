Welcome to the ai_notes wiki!


editere enviroment variabler  "sudo systemctl edit ollama.service" i terminal


Configuration Linux
If Ollama is run as a systemd service, environment variables should be set using systemctl.

Steps
Open a terminal and edit the systemd service for Ollama by running:

 sudo systemctl edit ollama.service

This will open an editor.

Under the [Service] section, add a line for each environment variable:

`[Service]`

`Environment="OLLAMA_HOST=0.0.0.0"`

`Environment="OLLAMA_ORIGINS=*"`

(indsættes med service og hele lortet)




Save the file and exit the editor.

Reload the systemd daemon to apply the changes:

 sudo systemctl daemon-reload

Restart the Ollama service:

 sudo systemctl restart ollama


------

GNU nano 7.2            /etc/systemd/system/ollama.service.d/.#override.conf7100412b7fc2a8a4                M     
### Editing /etc/systemd/system/ollama.service.d/override.conf
### Anything between here and the comment below will become the contents of the drop-in file

[Service] 
Environment="OLLAMA_HOST=0.0.0.0" 
Environment="OLLAMA_ORIGINS=*"

### Edits below this comment will be discarded


### /etc/systemd/system/ollama.service
# [Unit]
# Description=Ollama Service
# After=network-online.target
# 
# [Service]
# ExecStart=/usr/local/bin/ollama serve
# User=ollama
# Group=ollama
# Restart=always
# RestartSec=3
# Environment="PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/>
# 
# [Install]
# WantedBy=default.target

