Fasku osu! Exporter
==================

Extract the ZIP, then open FaskuOsuExporter.exe.

1. Choose Lazer or Stable in the sidebar. Settings remembers the library
   folders for both clients and your export destination. Close lazer before
   reading its database.
2. Use Home to export whole categories. Stable supports beatmaps, skins,
   and collections. Lazer also supports replay export.
3. Use Songs, Skins, or Collections to export individual items. Click a
   checkbox to toggle an item. Ctrl-click and Shift-click also work.
   Search and sort keep picks, including picks hidden by the filter.
4. Use Add to queue to collect songs and skins, then open Export queue
   from the footer. The queue can contain items from both clients.
5. After export, open .osz, .osk, or .osr files with the desired osu! client.
   Each beatmap archive includes all difficulties from that set.

Collections export only collection.db. Import referenced beatmaps first.
To replace collections in stable, close stable, back up its existing
collection.db, and then copy the exported database into its install folder.

Date sorting uses lazer's recorded date added or stable's folder creation
time. Copied or restored stable folders may have different creation times.
Lazer skin layouts are omitted from .osk files. Replays are copied as
stored. Lazer-specific mods and rulesets may require lazer.

Requires Windows x64 and .NET 10 Desktop Runtime. Lazer reads use Realm from
an installed copy of osu!lazer. Neither osu! client needs to be running.
If lazer was installed in a nonstandard location, set OSU_LAZER_BIN to the
folder containing Realm.dll and realm-wrappers.dll. Select the directory
holding client.realm and files as the lazer data folder.

Sidebar and app icon artwork provided by Fasku.
