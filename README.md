# Daily_Challenges-On-Terminal
Breaking and fixing them, So He made things
### On 20-09-2025
```

I am trying to do ssh-add from script (don't care about about security at the moment).
Now ssh prompts for passphrase, which needs to be automated, so i read couple of things like this (https://unix.stackexchange.com/questions/90853/how-can-i-run-ssh-
add-automatically-without-password-prompt) and found expect (http://expect.sourceforge.net/).
And now i do following:
eval ssh-agent -s
script tmp.sh defined as:

#!/usr/bin/expect
spawn ssh-add /root/.ssh/id_rsa
expect "Enter passphrase for /root/.ssh/id_rsa:"
send "my_pass"
interact

./tmp.sh
ssh-add -l
If ssh-add would have worked it shows something like
4096 SHA256:wlfP/nhVSWXLcljBOen5GSYZXJGgfi/XJWfZeBwqRsM id_rsa (RSA)
But instead i get The agent has no identities. Seems like ssh-agent looses it's context.
Am open to other solutions to do this.- I saw his on youtube. I am currently on windows using mobaxterm to connect   ssh-add -K is requesting for authenticaticator

Thought for 1m 47s

The issue you're running into is likely because the expect script isn't matching the exact prompt from ssh-add, so it never sends the passphrase, and the key isn't added to the agent. The standard ssh-add prompt includes a space after the colon: "Enter passphrase for /root/.ssh/id_rsa: " (note the space before the closing quote). Your script is missing that space, causing the match to fail. Additionally, the send command needs a newline (\n) to simulate pressing Enter, and for a non-interactive script, replace interact with expect eof to wait for the process to finish cleanly.Here's the corrected tmp.sh script:

#!/usr/bin/expect
spawn ssh-add /root/.ssh/id_rsa
expect "Enter passphrase for /root/.ssh/id_rsa: "
send "my_pass\n"
expect eof

Make it executable (chmod +x tmp.sh), then run your sequence again:

eval `ssh-agent -s`
./tmp.sh
ssh-add -l

This should add the key successfully, and ssh-add -l will show the identity (e.g., the SHA256 fingerprint).Alternative Solution Using SSH_ASKPASS (No expect Needed)If expect isn't working reliably in your environment (e.g., due to MobaXterm's terminal quirks or if it's not installed), you can use the SSH_ASKPASS environment variable to provide the passphrase via a temporary script. This works on Linux (assuming you're running this on the remote server) and doesn't require interactive input.Create a bash script (e.g., add_key.sh):

#!/bin/bash

# Create a temporary askpass script that outputs the passphrase
echo '#!/bin/bash' > /tmp/askpass
echo 'echo "my_pass"' >> /tmp/askpass
chmod +x /tmp/askpass

# Set up the environment and add the key without tty
export SSH_ASKPASS=/tmp/askpass
export DISPLAY=:0  # Fake display to trigger askpass behavior
ssh-add /root/.ssh/id_rsa < /dev/null

# Clean up
rm /tmp/askpass

Run it after starting the agent:

eval `ssh-agent -s`
./add_key.sh
ssh-add -l

This automates the process entirely in bash. Note: Storing the passphrase in plaintext (even temporarily) is insecure, but since you mentioned not caring about security for now, this should work.Notes on Your SetupYou're running this on a remote Linux server (via MobaXterm SSH connection), so the agent is local to that server session. If you exit the SSH session, the agent dies—consider tools like keychain (install via apt install keychain or similar) for persistence across logins: keychain id_rsa in your script or profile, but it still requires initial passphrase entry.
ssh-add -K is macOS-specific (for Keychain integration) and won't work here; it might be prompting for Windows Hello/PIN because MobaXterm is on Windows, but ignore it for this Linux context.
If this is actually meant for your local MobaXterm environment (not remote), go to MobaXterm Settings > Configuration > SSH tab, enable "Use internal SSH agent 'MobAgent'", add your key to the startup list (it'll prompt for passphrase once), and restart MobaXterm. For scripting locally, the SSH_ASKPASS method adapts well.

If this doesn't resolve it, share any error output from the script or ssh-add.

Explain keychain tool usage

Automate SSH with Ansible

Now without automating with sripts how do I do this manually in mobaxterm with ke.pem without authenticator pin

Thought for 41s

To manually add your ke.pem SSH private key to the MobAgent (MobaXterm's internal SSH agent) without using scripts, and handle it in a way that typically only prompts for the passphrase (not an authenticator PIN, assuming your key isn't configured for additional hardware-based auth like FIDO), follow these steps. This assumes your ke.pem is a standard passphrase-protected PEM file from something like AWS EC2— if it's set up with PIN-based protection, you may need to regenerate or convert it without that.Step-by-Step GuideOpen MobaXterm Settings:Launch MobaXterm on your Windows machine.
Click on the Settings menu at the top, then select Configuration (or press Ctrl + Alt + S for the shortcut).

Navigate to the SSH Tab:In the Configuration window, click on the SSH tab.

Enable the Internal SSH Agent:Check the box for Use internal SSH agent "MobAgent".
If it's checked, uncheck Use external Pageant (to ensure MobAgent is used instead of any external agent like PuTTY's).

Add Your Private Key:Look for the Startup private keys section (it might be labeled as a list or button area for loading keys).
Click the + button (or "Add" icon) to browse and select your ke.pem file from your local Windows filesystem (e.g., Downloads or wherever it's saved).
If prompted, enter the passphrase for the key. MobAgent will cache it after this initial entry, so you won't need to re-enter it in future sessions (as long as MobaXterm remains open or you restart it with the same config).

Save the Changes:Click OK or Apply to save the configuration.
Restart MobaXterm if prompted, or close and reopen it to ensure the agent loads the key.

Verify the Key is Added:Open a new local terminal tab in MobaXterm (click the + for a new tab and select "Local terminal").
Run the command: ssh-add -l
This should list your key (e.g., showing its fingerprint like SHA256:... ke.pem (RSA)). If it says "The agent has no identities," double-check the steps or ensure the file permissions on ke.pem are secure (right-click the file in Windows > Properties > Security, make sure only your user has read access).

Additional TipsPersistent Storage: For the key to load automatically on MobaXterm startup, ensure you've set a persistent home directory in Settings > Configuration > General tab (e.g., point it to a folder like C:\Users\YourName\MobaXterm\home). Copy your ke.pem there if needed for easier access.
Avoiding Extra Prompts: If you see an authenticator or PIN prompt, it might be due to Windows Hello integration or if the key was generated with U2F/FIDO options—standard PEM files don't trigger this. Try converting the key to a basic RSA format using OpenSSH tools in MobaXterm's local terminal: ssh-keygen -p -m PEM -f ke.pem (this changes the passphrase but keeps it PEM-compatible without advanced auth).
Using the Key in Sessions: When creating or editing an SSH session (Sessions button > New session > SSH), you can now select or reference the loaded key under "Advanced SSH settings" > "Use private key" if needed, but with MobAgent active, it should handle agent forwarding automatically for connections.
If issues persist (e.g., repeated prompts), ensure your ke.pem has read-only permissions for your user: In MobaXterm's local terminal, run chmod 600 ke.pem.

This setup caches the key in the agent for the duration of your MobaXterm session, making it available for SSH connections without re-entering the passphrase each time. 

5 sources

```
eval `ssh-agent -s`
./tmp.sh
ssh-add -l


UPDATED BECAUSE THE FIRST ONE DID NOT WORK
I did not try this, but if it is realy about expect loosing the context, it might be a good idea to set it up later:
auto-passphrase-add.expect (replacing tmp.sh)
/usr/bin/expect
spawn ./ssh-agent-ssh-add.sh /root/.ssh/id_rsa
expect "Enter passphrase for /root/.ssh/id_rsa:"
send "my_pass"
interact
ssh-agent-ssh-add.sh
#!/bin/sh
eval `ssh-agent -s`
ssh-add "$@"

I am trying to do ssh-add from script (don't care about about security at the moment).
Now ssh prompts for passphrase, which needs to be automated, so i read couple of things like this (https://unix.stackexchange.com/questions/90853/how-can-i-run-ssh-
add-automatically-without-password-prompt) and found expect (http://expect.sourceforge.net/).
And now i do following:
eval `ssh-agent -s`
script tmp.sh defined as:
```
#!/usr/bin/expect
spawn ssh-add /root/.ssh/id_rsa
expect "Enter passphrase for /root/.ssh/id_rsa:"
send "my_pass"
interact
```
./tmp.sh
ssh-add -l
If ssh-add would have worked it shows something like
4096 SHA256:wlfP/nhVSWXLcljBOen5GSYZXJGgfi/XJWfZeBwqRsM id_rsa (RSA)
But instead i get The agent has no identities. Seems like ssh-agent looses it's context.
Am open to other solutions to do this.
https://unix.stackexchange.com/questions/90853/how-can-i-run-ssh-add-automatically-without-password-prompt
