# dwm extras

## dwm

    sudo apt-get -y install dwm

## xbindkeys

    sudo apt-get -y install xbindkeys xbindkeys-config
    xbindkeys --defaults > ~/.xbindkeysrc
    echo 'xbindkeys &' >> ~/.xprofile

## xautolock

    sudo apt-get -y install xautolock suckless-tools
    echo 'xautolock -time 10 -locker slock &' >> ~/.xprofile

## yeahconsole

    sudo apt-get -y install yeahconsole
    echo 'yeahconsole &' >> ~/.xprofile
    # Default keybinding is Cntl-Alt-y

## dwb

    sudo apt-get -y install dwb
    dwbem -i adblock_subscriptions
    # Now launch dwb
    # And do :adblock_subscribe
