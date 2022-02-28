# PhantomMail 👻

Independently developed, simple CLI based email client.

Built principally with
- Terminal.Gui ([GitHub](https://github.com/migueldeicaza/gui.cs))
- [MailKit](https://www.mimekit.net) ([GitHub](https://github.com/jstedfast/MailKit))
- Microsft .NET Core [Configuration](https://docs.microsoft.com/en-us/dotnet/core/extensions/configuration?tabs=command-line), [Hosting](https://docs.microsoft.com/en-us/dotnet/api/microsoft.extensions.hosting?view=dotnet-plat-ext-6.0) and [Logging](https://docs.microsoft.com/en-us/dotnet/core/extensions/logging?tabs=command-line) Extensions
- [McMaster CommandLineUtils](https://natemcmaster.github.io/CommandLineUtils/docs/intro.html) and Hosting.CommandLine extensions
- [Serilog](https://serilog.net/) and Hosting/Configuration extensions

Not affiliated any other project, just using them.

Still in pre-alpha.

![image](https://user-images.githubusercontent.com/3766240/155912631-7904ef2c-e093-44a1-b4cb-9017721caf43.png)

Also supports light and dark mode as well as custom themes, which are saved in the json settings file.

![image](https://user-images.githubusercontent.com/3766240/155912757-fe47c4ed-0be1-4692-8884-54f992208657.png)
![image](https://user-images.githubusercontent.com/3766240/155912673-cee89d26-c4b0-4d33-860d-5de63de9b02a.png)

## Bonus - PhantomKit
- Library that makes encrypted json based settings vaults simple to use.
- Also provides simple code functions for various components of PhantomMail that you can break up, tweak, and re-use in your own variants.

## Documentation
- JSON File format (mostly human editable, except encrypted values- tamper evident): https://github.com/FreddieMercurial/PhantomMail/wiki/PhantomKit-Settings-Vault

## Note:
- Includes another copy of crc32 library cloned from [BrightChain](https://github.com/BrightChain/BrightChain), itself derived from stackoverflow and incrementally improved.