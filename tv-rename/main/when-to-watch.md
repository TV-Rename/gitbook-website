# Schedule

Once you have TV Rename up and running and behaving the way you want you’ll probably spend most of your time on this tab. If you wish you can make this tab open by default by changing the “Startup tab” setting in the [_**Display**_](../menu/preferences/display.md) tab of **Options>Preferences**.

The Schedule tab has two views, **List** and **Guide**, chosen with the tabs under the toolbar. Both show the same episodes, and TV Rename remembers which one you were using the next time it starts.

<figure><img src="../.gitbook/assets/schedule-list.png" alt=""><figcaption></figcaption></figure>

## List

Looking at the list in the main panel we see details of recent and future show episodes matching the TV shows found in the media library.

At the top of the panel episodes “Aired in the last 7 days” are shown (you can actually modify the number of days in the [_**General**_](../menu/preferences/general.md) tab of **Options>Preferences** if you wish).

In this example there are a number of episodes listed. A disk icon to the left of a show indicates that the episode was found in the media library and the magnifying glass to the left of a show indicates that the episode has aired, but cannot be found locally. Double clicking on a row thus indicated will do one of two things, set by “Double-click in Schedule does” in the [_**Display**_](../menu/preferences/display.md) tab of **Options>Preferences**:

* **Scan** (the default) scans that show and switches to the **Scan** tab.
* **Search** launches your default web browser (pointing to the search engine currently chosen on the toolbar, Google unless you have changed it) pre-loaded with search parameters to look for the missing file (configured in [**Options>TV Show Search Engines**](../menu/options-menu/search-engines.md)).

A green tick shows an episode that has aired and is no longer in the media library, but that TV Rename has [seen there before](my-tv-shows.md#seen-episodes). It appears instead of the magnifying glass when **Ignore Episodes Previously Seen** is ticked on the [Scan Settings](../menu/preferences/scan-settings.md) tab of **Options>Preferences**.

The next section indicates which shows already in the media library will be airing a new episode in the “Next 7 Days”.

“Returning Series” looks further ahead and lists the first new episode of each show found in the media library not already listed in “Next 7 Days”.

“Other Planned Episodes” shows the rest of the future episode information matching shows in the media library that the [data sources](../help-and-support/data-sources.md) know about.

The panel below the list shows a summary for the episode highlighted in the list (if there is one).

## Guide

The **Guide** shows the same episodes as a TV guide: seven day columns starting with yesterday, with a tile for each episode.

<figure><img src="../.gitbook/assets/schedule-guide.png" alt=""><figcaption></figcaption></figure>

### Tiles

Each tile shows the show’s banner, the show’s name, the season and episode with the episode name, and the time it airs with the network’s logo on the right. Each episode has its own tile, even when two episodes of a show air at the same time. When the list shows an icon for an episode, the tile shows the same icon in front of the show’s name, and hovering over it says what it means (**On disk**, **Previously seen** or **Missing**).

* **Click** a tile to show that episode in the details panel at the top. It also selects the episode in the list, so the summary panel below the Guide and the calendar follow it.
* **Double-click** a tile to do what double-clicking the episode in the list does (**Scan** or **Search**, as set in “Double-click in Schedule does”).
* **Right-click** a tile for the same menu as right-clicking the episode in the list.

Network logos come from TMDB. When there is no logo for a network, the network’s name is shown instead.

### Details panel

The top of the Guide shows the episode you clicked or, until you click one, the next episode to air (marked **Up next**): its poster, the show, the episode, when and on which network it airs (or aired), how long until it airs, and a short description of the show. The episode’s status (**On disk**, **Previously seen** or **Missing**) is shown next to the show’s name.

<figure><img src="../.gitbook/assets/schedule-guide-details.png" alt=""><figcaption></figcaption></figure>

* If the episode is in your media library, the file’s name and size are shown with **Watch** (plays it) and **Open folder** (opens the folder that holds it).
* If the episode has aired and isn’t in your media library, **Search** looks for it with the search engine chosen on the toolbar.

### Moving between weeks

**Earlier** and **Later** move a week at a time, and the numbers in brackets say how many episodes there are before and after the week shown. **Today** goes back to the current week. The dates shown are listed under the buttons.

Clicking a bold date on the calendar (below the Guide, on the right) moves the Guide to that week and outlines that day.

### Filter

**Filter** on the toolbar (shown in the Guide) narrows the schedule down to one show, network or day. Choose **All Shows**, **All Networks** or **All Days** to undo one of them, or **Clear All Filters** to undo them all.

<figure><img src="../.gitbook/assets/schedule-guide-filter.png" alt=""><figcaption></figcaption></figure>

The Guide and the list share the same filters, so a filter set in one view applies to the other as well. While a filter hides episodes, the Guide says how many, and **Clear** removes the filter.

<figure><img src="../.gitbook/assets/schedule-guide-filtered.png" alt=""><figcaption></figcaption></figure>

### Tiles menu

**Tiles** on the toolbar (shown in the Guide) chooses what each tile shows, and TV Rename remembers the choice:

* **Full tiles**: banner, show, episode, time and network.
* **No banners**: the same without the banner.
* **Compact (show and episode only)**: the show’s name and the season and episode number, so more fits on the screen.

<figure><img src="../.gitbook/assets/schedule-guide-tiles.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/schedule-guide-compact.png" alt=""><figcaption></figcaption></figure>

**Revert View** on the toolbar puts the Guide back to the current week, clears any filters and goes back to **Full tiles**.

### Colours

The Guide follows the theme you have chosen. With **Use Colours on Schedule** ticked in the [_**Display**_](../menu/preferences/display.md) tab of **Options>Preferences**, the day headings use the Schedule colours for past days, today and future days; without it, today’s heading is underlined.

**As mentioned elsewhere, the content presented by TV Rename is only as good as that found at the** [**data sources**](../help-and-support/data-sources.md) **(TMDB, TheTVDB and TVmaze) so please consider registering and helping to maintain their content - everybody benefits!**
