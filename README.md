options:
    version: 1.0.0
    update-url: "https://raw.githubusercontent.com/itsliel12/ip-lock/refs/heads/main/iplock.sk"

command /saveip <player>:
    permission: iplock.admin
    permission message: &cYou do not have permission to use this command.
    trigger:
        if arg-1 is online:
            set {iplock::%uuid of arg-1%} to ip of arg-1
            send "&aSuccessfully locked &e%arg-1%&a to IP: &e%ip of arg-1%" to sender
            send "&6Your account has been locked to your current IP by an administrator." to arg-1
        else:
            send "&cThat player must be online so the system can read their IP address." to sender

command /unlockip <offlineplayer>:
    permission: iplock.admin
    permission message: &cYou do not have permission to use this command.
    trigger:
        if {iplock::%uuid of arg-1%} is set:
            delete {iplock::%uuid of arg-1%}
            send "&aSuccessfully removed IP lock for &e%arg-1%&a." to sender
        else:
            send "&cThis player does not have an IP lock set." to sender

on connect:
    if {iplock::%player's uuid%} is set:
        if {iplock::%player's uuid%} is not ip of player:
            kick player due to "&cSecurity Alert: Your current IP does not match the registered owner of this account."

on load:
    send "[IP-Lock] Checking for updates..." to console
    download from {@update-url} to "plugins/Skript/scripts/iplock_new.tmp"
    set {_line} to line 2 of file "plugins/Skript/scripts/iplock_new.tmp"
    if {_line} does not contain "version: {@version}":
        send "[IP-Lock] A new update was found! Overwriting old file..." to console
        move file "plugins/Skript/scripts/iplock_new.tmp" to "plugins/Skript/scripts/iplock.sk"
        execute console command "sk reload iplock"
        send "[IP-Lock] Successfully updated to the latest version!" to console
    else:
        send "[IP-Lock] You are running the latest version ({@version})." to console
        delete file "plugins/Skript/scripts/iplock_new.tmp"
