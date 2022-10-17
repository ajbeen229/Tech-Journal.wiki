# Windows Commands (in order)

## ***Whoami***
> Displays the user's name

## ***Hostname***
> Displays the name of the computer

## ***ping `address`***
> Sends a packet to the address four times by default, displaying packet loss information
> **Options**
>> `-n {number}`: Pings the address a specified number of times.

## ***ipconfig***
> Displays IP configuration data
>
> **Options**
>> `/all`: This option displays more information about the IP information than normal.

## ***tracert `address`***
> Displays information about which paths packets take to reach a destination
>
> **Options**
>> `-h {number}`: This specifies the maximum number of hops the trace should take.

# Linux Commands (in order)

## ***pwd***
> Print the current working directory

## ***cd `<path>`***
> change directory to the desired path, absolute or relative
>> `..` goes up one level

## ***ls***
> list directories and files within the current directory
>> 'ls -l` will print a long format showing file permissions

## ***man***
> The manual for any command.

## ***mkdir `<name>`***
> Make a new directory with the given name

## ***sudo***
> Elevates privileges for one command
>> `sudo -i` will elevate privileges until the exit command is executed

## ***groups***
> Display the groups the user is a part of

## ***history***
> Displays a list of commands the current user has executed during their session
>> Can be combined with `head/tail -n <number>` to only print a certain number of commands.

## The pipe command `|`
> This allows for the combination of two commands, the second one usually not accessible by itself.
>
> For example
>> `history | head -n 10`
>>
>> This command will print the history, but with the pipe modifier it will only print the first 10 (head 10)
















 










