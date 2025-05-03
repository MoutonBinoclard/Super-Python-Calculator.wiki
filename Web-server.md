## Run the web server (beta)
You can now open a web server ! It's very not that great, but hey, at least it's available !
(You may need to run another instance of python for this to work, and it may not work on all OS)

## Prerequisites
- Python 3.8 or higher
- Flask (pip install flask)
- Pyngrok (pip install pyngrok)

## Configure Ngrok
- Go to [ngrok.com](https://ngrok.com/) and create an account.
- Grab your auth token (you can find it in [your dashboard](https://dashboard.ngrok.com/get-started/your-authtoken))
- Open the terminal (in VS Code or CMD) and run the following command:
```bash
ngrok config add-authtoken <your_authtoken>
```
(replace `<your_authtoken>` with your auth token)

## Start the web server
In the ```SPC_web``` folder, run the script ```web.py``` with Python directly or VS Code.

You should have then a link you can share like this one :
```bash
https://f209-2a02-842a-53a0-c201-4981-e082-1b37-b9aa.ngrok-free.app
```
(It's a random link, it will change every time you run the script)

## Note
- If you close the terminal, the server will stop.
- If you want to stop the server, press ```CTRL + C``` in the terminal.
- You need to run SPC to update the data in the web server.
- You cannot run two python instances on VS Code. That's why I open the web server with the python executable directly.