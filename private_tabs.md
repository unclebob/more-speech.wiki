# `private/tabs`

This file describes the tabs that appear at the top of the `more-speech` window.  Each tab contains a list of messages to which a "filter" has been applied.  

This file should look something like this.

	{
		:all {:selected [] :blocked []}
		:follow {
		  :selected [
		  	21246770812543932996565263616585479156439335306955512005134730726107870598325
		  	27111869627651814028705845497058203729047628342980034088963590491854140491165N
		  	23014083432647205474368140880651813037702935564666483148369114454204290228805N
		  	16r000efb87deca3a8e44c720e9ec1f95fbe87a20e8c7004f80d837cb34c28becbf
		  ]
		  :blocked []
		}
		:topics {
		  :selected [
		    14541804547532246811723463765138059429863347296477732520961337987909299799N
		    16rcb83ed3caa958247f4cf397ebe4bd9802ec8b88732d0d1db823196c69d24dc42
		    ]
		    :blocked []
		}
	}

The `:all` tab is necessary.  At some point I'll simply force it to exist and then you won't have to put it here.  But for now, put it here.

The other tabs are optional, and you can have as many as you like, and name them anything you like.  

Each tab has two lists:

 * :selected Contains a list of all the ids you want to follow.  
   * An id can be the public key of a user, in which case the tab will contain messages authored by that user.
   * Or, an id can refer to a root message, in which case the tab will contain that message and all messages that are in the reply chain of that root.
   * Or, an id can refer to a message that is a reply to another, in which case the tab will contain that message and any _direct_ replies to that message.
 * :blocked Contains a list of all the ids that you _don't_ want to see in that tab.
 
 At the moment this file is maintained manually.  If you want to follow someone you have to copy their id from the article window and then paste it into that file.  Then restart `more-speech`.  

One day soon I want GUI gestures that will allow you to update the filters and add new tabs.