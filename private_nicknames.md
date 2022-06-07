# `private/nicknames`

This file contains the map of public keys to nicknames.  You can start it out looking like this:

`{}`

Or, if you like, you can add a few nicknames that you happen to know.  Then it should look like this:

	{
		16r2ef93f01cd2493e04235a6b87b10d3c4a74e2a7eb7c3caf168268f6af73314b5 "unclebobmartin"
	}

The `16r` is clojure's way of identifying a hexidecimal number.  It doesn't need to be hexidecimal, it could be decimal if you like.

	{
		21246770812543932996565263616585479156439335306955512005134730726107870598325N "unclebobmartin"	
	}

The `N` on the end is clojure's way of identifying a `BigInteger`.  

The `name` must be 15 or fewer characters and must match the regular expression [\w\-]+

`more-speech` will update this file for you with every profile it encounters.  It will gradually get larger as you encounter more users.

