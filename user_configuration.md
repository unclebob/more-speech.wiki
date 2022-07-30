    {:export-user-profile
      {:export-after-days <int> 
       :last-time-exported <seconds since epoch>
      }
    }

 * `export-user-profile` This group of variables controls how often the profile metadata for this user will be sent to the relays.
   * `:export-after-days` The number of days to wait since the last time the profile was sent.  Defaults to 7.
   * `:last-time-exported` The time in _seconds_ since the epoch that the profile was last sent. 
    `(quot System/currentTimeMillis 1000)` Set automatically.  Change to 0 if you want your profile sent immediately. 