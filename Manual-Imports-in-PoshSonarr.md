So one of the newest features of [v1.4.0](https://github.com/Yevrag35/PoshSonarr/releases/tag/v1.4.0) is the ability to do manual imports into Sonarr.  I've wanted this cmdlet since I started making this module, but just never had the time to sit down and look at the details needed to make this work.

In order for a manual import to viable you must, obviously, match the download to a currently added series within the database, and then map it to the correct episode/season in the series.  Through the Sonarr web page, you do this by going to /wanted/missing, clicking "Manual Import", entering a path to the download, and viewing the results.

---

This is __Get-SonarrManualImport__'s job.  It will simply retrieve the possible import files located at the path you specify to the command.

```powershell
$mi = Get-SonarrManualImport -Path '\\MEDIA\Downloads'
# or
$mi = Get-ChildItem -Path "/temp" -Filter "downloads" -Directory | Get-SonarrManualImport

$mi
#### RESULTS
# Episodes     : {}
# Id           : 778407105
# Name         : [Judas] Re.Zero kara Hajimeru Isekai Seikatsu - S02E03
# Quality      : HDTV-1080p
# RelativePath : [Judas] Re.Zero kara Hajimeru Isekai Seikatsu - S02E03.mkv
# Rejections   : {Unknown Series}
# Series       :
# SizeOnDisk   : 277871646
```

Just like in the web interface, Sonarr will normally reject any unidentified episodes and state what the reason for the rejection was.  In this case, we have a rejection for the episode being of an "unknown series".  In the web UI, this would be where you'd fill the information manually: selecting the series, picking the season, and finally, picking the episode number.  After setting all that, Sonarr will allow you to import the episode.

In the PowerShell module, this is all accomplished through modifying the returned object.

So, in reality, because the 'series' is unknown to Sonarr, we have to go add it first.  In this example, the series is "Re:ZERO -Starting Life in Another World-".  We'll add it to Sonarr with the following commands:

```powershell
$quality = Get-SonarrQualityProfile -Name "*1080p"
$series = Search-SonarrSeries -Name "Re:Zero" -Strict | Add-SonarrSeries -RootFolderPath "/media/shows/anime" -Type Anime -QualityProfileId $quality.Id -UseSeasonFolders -PassThru
```

We have now added the show to Sonarr __and__ stored it in a variable <code>$series</code> for our use in doing the manual imports.  __Normally__, just adding the series and retrying the <code>Get-SonarrManualImport</code> command would do the trick...

_But what if it doesn't?_

## Apply the corrections

The first order of business would be to apply the series to the manual import object so it's not "unknown".  This is done through a method on the manualimport object aptly named "ApplySeries".  So we will apply like so:

```powershell
$mi.ApplySeries($series)

#### RESULTS
# Episodes     : {}
# Id           : 778407105
# Name         : [Judas] Re.Zero kara Hajimeru Isekai Seikatsu - S02E03
# Quality      : HDTV-1080p
# RelativePath : [Judas] Re.Zero kara Hajimeru Isekai Seikatsu - S02E03.mkv
# Rejections   : {Unknown Series}
# Series       : Re:ZERO -Starting Life in Another World-
# SizeOnDisk   : 277871646
```

Perfect!  Now the series is known, but we still have to tell Sonarr which episode it is.  Let's use the Series object we have in <code>$series</code> to retrieve the proper episode to map it to.  According to the file name, we can discern that it's Episode 3 of Season 2.  We can pipe the series object to a Get-SonarrEpisode:

```powershell
$ep = $series | Get-SonarrEpisode "S1E3"
``` 

Now that we have the proper episode, all that's left to do is map it to the manual import result.  We do this by adding the <code>$ep</code> variable of the episode we gathered to the "Episodes" list of the manual import object.

```powershell
$mi.Episodes.Add($ep)
```

Excellent!  Our import has been properly identified in order to be imported successfully.  You can verify it's ready to post with <code>$mi.IsReadyToPost()</code>
```powershell
$mi.IsReadyToPost()
```

## Invoke-SonarrManualImport

Our manual import episode is ready to go.  We now use the above command to import it into Sonarr.  It can either be piped or tacked on as an explicit parameter.  Either way, all manual imports objects will be batched together into 1 issued command.

```powershell
$mi | Invoke-SonarrManualImport 

#### RESULTS
# Command             : ManualImport
# IsManual            : True
# Id                  : 3270357
# Priority            : Normal
# Queued              : 7/27/2020 9:34:53 PM -04:00
# SendUpdatesToClient : True
# Started             : 7/27/2020 9:34:53 PM -04:00
# StateChangeTime     :
# Status              : Queued
# State               : queued
# Trigger             : Manual
# UpdateScheduledTask : True
```

The import is off, and you will be returned a CommandOutput object (Job).  You can check the status of the job now very easily with the new cmdlet __Get-SonarrCommandHistory__.  The import we ran was automatically added to our session's history as a "non-finished" job.  Every time we run <code>Get-SonarrCommandHistory</code>, the jobs that were unfinished before will have their statuses rechecked.  If they've been found to be updated, their new statuses will be reflected in the output.

```powershell
Get-SonarrCommandHistory

#### RESULTS
Command : ManualImport
Ended   : 7/27/2020 9:34:58 PM -04:00
Id      : 3270357
Started : 7/27/2020 9:34:53 PM -04:00
Status  : Completed
```