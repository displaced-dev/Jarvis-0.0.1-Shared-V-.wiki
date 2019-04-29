# Setting up the App

If you wish to use the app, you can easily use it.

First, pair your phone with the pi:
<br>
1. Go to your home directory
2. Run `bluetoothctl`
3. Type `discoverable on`
4. On your phone, simply go to bluetooth settings and pair with the raspberry pi.
5. Type `exit`

Next, go to line 75 in commands.py. It should look something like this:
<br>
`addr = "50:55:27:8C:E1:06"`
<br>
If you need help finding your uuid go to: [https://github.com/HackerVis/Jarvis-0.0.1-Shared-V-/wiki/App-Help](https://github.com/HackerVis/Jarvis-0.0.1-Shared-V-/wiki/App-Help)

Once that is all complete, you can use that app freely! Simply install the apk from the repository.
<br>
The password is JarvisV1, though you can change it.