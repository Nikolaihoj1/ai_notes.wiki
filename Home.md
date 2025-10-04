Welcome to the ai_notes wiki!


editere enviroment variabler  "sudo systemctl edit ollama.service" i terminal


Configuration Linux
If Ollama is run as a systemd service, environment variables should be set using systemctl.

Steps
Open a terminal and edit the systemd service for Ollama by running:

 sudo systemctl edit ollama.service

This will open an editor.

Under the [Service] section, add a line for each environment variable:

 [Service]
 Environment="OLLAMA_HOST=0.0.0.0"
 Environment="OLLAMA_ORIGINS=*"

Save the file and exit the editor.

Reload the systemd daemon to apply the changes:

 sudo systemctl daemon-reload

Restart the Ollama service:

 sudo systemctl restart ollama