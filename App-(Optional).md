# Setting up the App

If you wish to use the app, you can easily use it.

First, pair your phone with the pi:
<br>
1. Go to your home directory
2. Run `bluetoothctl`
3. Type `discoverable on`
4. On your phone, simply go to bluetooth settings and pair with the raspberry pi.
5. Type `exit`

Next, go to line 239 in JARVIS.py. It should look something like this:
<br>
`uuid = "94f39d29-7d6d-437d-973b-fba39e49d4ee"`
<br>
Change the number in quotes to your uuid. Do this on line 251 as well.
<br>
If you need help finding your uuid go to: [https://github.com/HackerVis/Jarvis-0.0.1-Shared-V-/wiki/App-Help](https://github.com/HackerVis/Jarvis-0.0.1-Shared-V-/wiki/App-Help)

Once that is all complete, you can use that app freely! Simply install the apk from the repository.
<br>
The password is JarvisV1, though you can change it.