# `private/keys`

This file contains your user profile. It should look like this:

	{
	:name "your nickname"
	:about "some string that describes you"
	:picture "https://url-to-your-avatar"
	:nipO5 "your-user-name@your-registry" [optional]
	:lud16 "your lightning address" [optional]
	:public-key "your public key"
	:private-key "<your private key>"
	}
	
 * **name:** This is the name you have chosen for yourself.
 * **about:** Anything description you want.
 * **picture:** The url of your avatar, make sure you access it with `https`.
 * **nip05:** The "managing identifier" you use for user name verification.  It looks like an email address.  See: nostrplebs.com
 * **lud16:** Your lighting address (looks like an email).
 * **public-key:** A string containing your 32 byte public key in lower case hexadecimal.  
 * **private-key:** A string containing your 32 byte _private_ key in lower case hexadecimal.  Having this key in plain text in a text file should encourage you to keep your computer password protected.
 
  When you start up `more-speech` it checks your [[private/user-configuration|user_configuration]] settings to determine if it is time to send your profile out to the network.  It will also send it out if you have made any changes in the `keys` file.