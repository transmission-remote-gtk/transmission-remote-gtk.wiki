# Introduction
The local command feature was introduced in 0.7, allowing you to call another application or script with details of one or more torrents. For example, to open a remote folder or download it to your local host.

# Details
Local commands can be configured through the local settings dialog. They are associated with the current profile. Set a label, and a command with variables.

Commands can be invoked by right clicking on a torrent/torrents, where you will see the commands in the menu or in a commands submenu if you have defined a few.

# Variables
The syntax for variables is %{variablename}.

A variable name is either
-  a member in the torrent response object from the server.
    - See: [The Transmission RPC spec](https://github.com/transmission/transmission/blob/main/docs/rpc-spec.md) in the 'torrent-get' section.
    - Examples: `%{full-path}` `%{name}` `%{hash}` `%{id}` `%{downloadDir}`

- profile configuration.
    - See: a profile object in the config file. This is typically ~/.config/transmission-remote-gtk/config.json on UNIX, and C:\Users\USER\Local Settings\Application Data\transmission-remote-gtk on Windows.
    - Examples: `%{hostname}` `%{profile-name}`

- something in the latest session-get response (remote settings).*
    - See [The Transmission RPC spec](https://github.com/transmission/transmission/blob/main/docs/rpc-spec.md) in the 'session-get' section.
    - Examples: `%{download-dir}`

# Delimiters
If you would like to execute with multiple torrents in the arguments, set a delimiter in square brackets after the variable. For example, this will pass each ID as a separate argument (because it is separated by spaces). Or you could use a comma in the square brackets, to get a single argument where the IDs are separated by commas).
```
    konsole -e ssh -t server.domain bash -i ~/bin/tmr-ssh.sh %{id}[ ]
```
# Pull script
[An example script which uses this feature to download one or more torrents using rsync.](https://github.com/ajf8/transmission-remote-gtk/blob/master/extra/tpull.sh)

# Examples
- `dolphin 'sftp://%{hostname}%{full-path}'`
- `konsole -e ssh -t server.domain bash -i ~/bin/tmr-ssh.sh %{id}`
- `konsole -e ssh -t server.domain bash -i ~/bin/tmr-ssh.sh %{id}[ ]`
- `transmission-remote %{hostname}:%{port} -n %{username}:%{password} -t %{id} --move /home/ajf88/test`
- `sh -c "transmission-remote %{hostname} -t %{id} -i | grep -ioE '(https?://|www\.).*' | xargs xdg-open"`
- `sh -c "echo %{full-path} | sed 's/\/home\/username/smb:\/\/hostname\/sharename/' | xargs -0 xdg-open"`