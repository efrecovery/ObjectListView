# ObjectListView

> ObjectListView is a C# wrapper around a .NET ListView. It makes the ListView much easier to use and teaches it some neat new tricks.

[Phillip Piper](https://sourceforge.net/u/grammarian/profile/) created an awesome C# wrapper around a .NET `ListView`. He calls his `ObjectListView` a *".NET ListView on caffeine, guarana and steroids."*

This fork implements updates and minor enhancements and is available from the public geomatics.io [MyGet](http://www.myget.org/) feed:

https://www.myget.org/feed/geomatics/package/nuget/ObjectListView.Official

## Target frameworks (Dec 28, 2026)

`EFR.ObjectListView` (`ObjectListView/ObjectListView.csproj`) targets `net472;net481;net7.0-windows;net10.0-windows`. Previous targets were `net472;net7.0-windows`; no target was dropped.

Repo verified as efrecovery/ObjectListView, the EF Recovery fork (PackageId EFR.ObjectListView). Keep the fork: it carries the auto-select fix that never landed in ObjectListView.Official, so do not swap to the official package. Per-framework conditions were extended: net481 gets the .NET Framework references and System.Resources.Extensions, net10.0-windows gets UseWindowsForms and the SYSLIB0011 suppression. BinaryFormatter note: SaveState/RestoreState serialize ObjectListViewState with BinaryFormatter. That is suppressed with SYSLIB0011 on net7.0-windows and net10.0-windows so it compiles, but BinaryFormatter throws at runtime on modern .NET (9 and later), so state save/restore will fail at runtime on net10.0-windows until the state format is replaced. Rob accepted this Dec 28, 2026; replacement is tracked in issue #8.

Publish note: `.github/workflows/pr-build.yml` and `.github/workflows/publish-nuget.yml` set up the .NET 8.0.x and 10.0.x SDKs.
