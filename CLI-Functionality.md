***This aspect of the RTTK documentation is not yet complete.***

The CLI functionality aspect of the RTTK project refers to commands passed through the command line interface. In addition to CLI functionality, RTTK also offers [[ Shell Functionality ]] that can be run within the CLI which offers a more guided experience. The CLI functionality of RTTK is designed to be intuitive, however, for those who have never used RTTK before and for those who have prior experience with other cyber tools, the shell mode is recommended since some of the flags are different from other tools and the formatting is also different.

## The RTTK Shell
Running the `rttk.py` script alone will run RTTK in shell mode. RTTK can also be run by passing the true path of the `rttk.py` to the CLI, no `python` initialization statement is needed.

```
C:\RTTK\code> python rttk.py

┌──(user㉿kali)-[~]
└─$ python3 rttk.py

Mac: python rttk.py
```
> For any issues running a python program on any of these systems visit the [CSDEV.py Python troubleshooting page](https://github.com/CameronAuler/CSDEV.py/wiki/Python-Troubleshooting) for a possible fix.

## CLI Tool Functionality

To run RTTK tools from the CLI, simply pass the tool command or the abbreviated tool command after the initial `rttk.py` file. Running tools without flags or without the correct flags/flag input will prompt the tools shell which will ask the user for more information about what they are trying to use the tool for and for the flag input that the tool still requires to run.

```
python rttk.py nscan
python rttk.py ns
```

If flags are passed correctly to the tool, then the tool will run the specified scan with any other criteria that were passed within the command.

```
python rttk.py ns tcp 192.168.1.100 0-1000
```