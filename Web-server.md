## Run the web server (beta)
You can now open a web server ! It's very not that great, but hey, at least it's available !
(You may need to run another instance of python for this to work, and it may not work on all OS)

How to proceed ? (one method among many)
0. Make sure you have the required libraries installed (Flask, Flask-Cors, etc.). You may also need to follow a tutorial to configure ngrok
1. Open the file in the SPC_web folder called `SPC_web.py` with python (I run it without IDE, since VS doesnt support two instances of python at the same time)
2. When you launch the script, you should these lines in the console:
   ```
    * ngrok tunnel: NgrokTunnel: "https://4db8-37-65-10-130.ngrok-free.app" -> "http://localhost:5000"
   * Local:        http://127.0.0.1:5000
   * Serving Flask app 'web'
   * Debug mode: off
   WARNING: This is a development server. Do not use it in a production deployment. Use a production WSGI server instead.
   * Running on all addresses (0.0.0.0)
   * Running on http://127.0.0.1:5000
   * Running on http://192.168.1.135:5000
   ```
   you'll just need to copy the first link (the one with ngrok) and paste it in your browser ! (Make sure you don't close the console, or the server will stop running. Also the url changes every time you run the script, so you'll need to copy it again if you close the tab)
3. Now when you'll launch the SPC.py script, you'll be able to see the leaderboard in your browser ! (You may need to refresh the page if you already had it open)

## Why it's in beta ?
Because I have no idea on how to configure Ngrok correctly lmao !  
I guess the correct methode is to play around and find out