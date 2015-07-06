# dwm extras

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


