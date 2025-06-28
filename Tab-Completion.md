Tab completion is supported, but requires the following manual activation steps:

1. [Enable tab completion](https://learn.microsoft.com/en-us/dotnet/standard/commandline/how-to-enable-tab-completion#enable-tab-completion)
   for command-line apps built on `System.CommandLine`.
2. Register the application with
   ```powershell
   dotnet-suggest register --command-path $env:ProgramW6432'\usbipd-win\usbipd.exe'
   ```
