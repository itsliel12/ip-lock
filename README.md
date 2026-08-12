options:
    # 1. Update this number inside your online file whenever you change your code!
    version: 1.0.0
    
    # 2. Put your exact RAW GitHub link or text hosting URL here:
    update-url: "https://githubusercontent.com"

# ==========================================
# 1. IP LOCK & CORE MECHANICS
# ==========================================

# Command to lock a specific player to their current EXACT IP address
command /saveip <player>:
    permission: iplock.admin
    permission message: &cYou do not have permission to use this command.
    trigger:
        if arg-1 is online:
            # Grabs and saves the player's full exact IP address
            set {iplock::%uuid of arg-1%} to ip of arg-1
            
            send "&aSuccessfully locked &e%arg-1%&a to IP: &e%ip of arg-1%" to sender
            send "&6Your account has been locked to your current IP by an administrator." to arg-1
        else:
            send "&cThat player must be online so the system can read their IP address." to sender

# Command to remove the IP lock if a player gets locked out
command /unlockip <offlineplayer>:
    permission: iplock.admin
    permission message: &cYou do not have permission to use this command.
    trigger:
        if {iplock::%uuid of arg-1%} is set:
            delete {iplock::%uuid of arg-1%}
            send "&aSuccessfully removed IP lock for &e%arg-1%&a." to sender
        else:
            send "&cThis player does not have an IP lock set." to sender

# Intercept players during the connection phase
on connect:
    if {iplock::%player's uuid%} is set:
        # Compare the incoming exact IP with the saved exact IP
        if {iplock::%player's uuid%} is not ip of player:
            kick player due to "&cSecurity Alert: Your current IP does not match the registered owner of this account."


# ==========================================
# 2. AUTOMATIC UPDATER (Requires SkUtilities addon)
# ==========================================

# Run the update check automatically when the script loads or reloads
on load:
    send "[IP-Lock] Checking for updates..." to console
    
    # Download the text from your update URL into a temporary file
    download from {@update-url} to "plugins/Skript/scripts/iplock_new.tmp"
    
    # Read the version configuration line from the temporary file (line 3 contains version)
    set {_line} to line 3 of file "plugins/Skript/scripts/iplock_new.tmp"
    
    # Check if the downloaded file has a different version string
    if {_line} does not contain "version: {@version}":
        send "[IP-Lock] A new update was found! Overwriting old file..." to console
        
        # Replace the old script with the newly downloaded script
        move file "plugins/Skript/scripts/iplock_new.tmp" to "plugins/Skript/scripts/iplock.sk"
        
        # Reload the script automatically so changes take effect instantly
        execute console command "sk reload iplock"
        send "[IP-Lock] Successfully updated to the latest version!" to console
    else:
        send "[IP-Lock] You are running the latest version ({@version})." to console
        # Delete the temporary file since no update is needed
        delete file "plugins/Skript/scripts/iplock_new.tmp"
