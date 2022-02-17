# Getting started
  
## macOS

0. Download ([for a pre-2021 / Intel mac](https://github.com/Contextualist/mcim/releases/latest/download/mcim-x86_64-apple-darwin.zip) or [for a since-2021 / Apple silicon mac](https://github.com/Contextualist/mcim/releases/latest/download/mcim-aarch64-apple-darwin.zip)) and extract the program.
1. <kbd>⌘</kbd> + <kbd>Space</kbd> to open Spotlight. Type to search `terminal` and <kbd>Enter</kbd> to open a terminal window.
2. Type `cd ` ("c d space"), then drag the program and drop into the terminal window. Delete the part after the last slash. e.g. If your program is `/Users/name/Downloads/mcim`, then you should ends up with `cd /Users/name/Downloads/`. Press <kbd>Enter</kbd> and now you are at where the program is located.
3. Type `./mcim 2.2 0 128 10000` and <kbd>Enter</kbd> to run. After a few seconds you have a CSV file at the same location as the program that contains the energy and magnetization results. Check [README](https://github.com/Contextualist/mcim) for interpretaion of parameters.

NOTE: macOS doesn't trust softwares downloaded from the Internet by default, so you might need to give permission manually after the system reject it for the first run: go to System Preference > Security & Privacy; under the General tab, you can see a button saying something like "open anyway" and that should work.


## Windows

0. [Download](https://github.com/Contextualist/mcim/releases/latest/download/mcim-x86_64-pc-windows-msvc.zip) and extract the program.
1. Open search. Type `cmd` and <kbd>Enter</kbd> to open a terminal window.
2. Type `cd ` ("c d space"), then drag the program and drop into the terminal window. Delete the part after the last slash. e.g. If your program is `C:\Users\name\Downloads\mcim.exe`, then you should ends up with `cd C:\Users\name\Downloads\`. Press <kbd>Enter</kbd> and now you are at where the program is located.
3. Type `mcim.exe 2.2 0 128 10000` and <kbd>Enter</kbd> to run. After a few seconds you have a CSV file at the same location as the program that contains the energy and magnetization results. Check [README](https://github.com/Contextualist/mcim) for interpretaion of parameters.

---

**Tips**

To get the last 50 rows (i.e. data points) of your output, do:

* (macOS) `tail -n 50 output.csv > output-l50.csv`
* (Windows) `powershell Get-Content output.csv -Wait -Tail 50 > output-l50.csv`