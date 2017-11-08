# API

<img height="500" src="https://github.com/GRnice/PandwarfDefenderProject/blob/master/wiki/Settings.png"/>

you can contact an API when an attack is detected.
Type the url in the input and left the settings page.

Now when an brute force attack is detected the given url is called with a post request.

The post request contains one paire of Strings : {"message", "PandwarfDefender_Attack_detected"}