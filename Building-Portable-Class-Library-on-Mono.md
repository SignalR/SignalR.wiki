mono .nuget/nuget.exe install src/Microsoft.AspNet.SignalR.Client.Portable/packages.config -OutputDirectory packages

xbuild src/Microsoft.AspNet.SignalR.Client.Portable/Microsoft.AspNet.SignalR.Client.Portable.csproj 
```
XBuild Engine Version 3.0.12.0
Mono, Version 3.0.12.0
Copyright (C) Marek Sieradzki 2005-2008, Novell 2008-2011.

Build started 6/30/2013 9:56:37 AM.
__________________________________________________
Project "/Users/signalr/dev/src/Microsoft.AspNet.SignalR.Client.Portable/Microsoft.AspNet.SignalR.Client.Portable.csproj" (default target(s)):
/Users/signalr/dev/src/Microsoft.AspNet.SignalR.Client.Portable/Microsoft.AspNet.SignalR.Client.Portable.csproj:  warning : Target 'AssignProjectConfiguration', not found in the project
	Target RestorePackages:
		Executing: mono ../../.nuget/NuGet.exe install "packages.config" -source "https://nuget.org/api/v2/;http://www.myget.org/F/aspnetwebstacknightly/;http://www.myget.org/F/katana/" -o "../../packages"
	Target PrepareForBuild:
		Configuration: Debug Platform: AnyCPU
	Target GetReferenceAssemblyPaths:
/Library/Frameworks/Mono.framework/Versions/3.0.12/lib/mono/4.0/Microsoft.Common.targets:  warning : Unable to find framework corresponding to the target framework moniker '.NETPortable,Version=v4.0,Profile=Profile158'. Framework assembly references will be resolved from the GAC, which might not be the intended behavior.
	Target ResolveAssemblyReferences:
/Library/Frameworks/Mono.framework/Versions/3.0.12/lib/mono/4.0/Microsoft.Common.targets:  warning : Reference 'mscorlib, Version=2.0.5.0, Culture=neutral, PublicKeyToken=7cec85d7bea7798e, Retargetable=Yes' not resolved
		For searchpath /Users/signalr/dev/packages/Newtonsoft.Json.5.0.6/lib/portable-net40+sl4+wp7+win8
		Considered '/Users/signalr/dev/packages/Newtonsoft.Json.5.0.6/lib/portable-net40+sl4+wp7+win8/mscorlib' as a file, but the file does not exist
		Considered '/Users/signalr/dev/packages/Newtonsoft.Json.5.0.6/lib/portable-net40+sl4+wp7+win8/mscorlib.exe' as a file, but the file does not exist
		Considered '/Users/signalr/dev/packages/Newtonsoft.Json.5.0.6/lib/portable-net40+sl4+wp7+win8/mscorlib.dll' as a file, but the file does not exist
		For searchpath {CandidateAssemblyFiles}
		Warning: {CandidateAssemblyFiles} not supported currently
		For searchpath {HintPathFromItem}
		HintPath attribute not found
		For searchpath {TargetFrameworkDirectory}
		For searchpath {PkgConfig}
		Considered mscorlib, Version=2.0.5.0, Culture=neutral, PublicKeyToken=7cec85d7bea7798e, Retargetable=Yes, but could not find in any pkg-config files.
		For searchpath {GAC}
		Considered mscorlib, Version=2.0.5.0, Culture=neutral, PublicKeyToken=7cec85d7bea7798e, Retargetable=Yes, but could not find in the GAC.
		For searchpath {RawFileName}
		Considered '/Users/signalr/dev/src/Microsoft.AspNet.SignalR.Client.Portable/mscorlib, Version=2.0.5.0, Culture=neutral, PublicKeyToken=7cec85d7bea7798e, Retargetable=Yes' as a file, but the file does not exist
		For searchpath bin/Debug/
		Considered '/Users/signalr/dev/src/Microsoft.AspNet.SignalR.Client.Portable/bin/Debug/mscorlib' as a file, but the file does not exist
		Considered '/Users/signalr/dev/src/Microsoft.AspNet.SignalR.Client.Portable/bin/Debug/mscorlib.exe' as a file, but the file does not exist
		Considered '/Users/signalr/dev/src/Microsoft.AspNet.SignalR.Client.Portable/bin/Debug/mscorlib.dll' as a file, but the file does not exist
```