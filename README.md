# Moon Phases Calendar Merge

I honestly cannot remember where this code came from. It may be that I stumbled
across Kanshi Tanaike's [Batch Request](https://github.com/tanaikech/BatchRequest)
code and used some of the example code that they provide. Full credit to them.

Anyway, this code uses
[Google Apps Scripts](https://script.google.com/home)
and
[clasp](https://developers.google.com/apps-script/guides/clasp)
to pull moon phase data from Google's Phases Of The Moon calendar. The events
are translated into Moon emoji then merged into a given Google Calendar. Why?
Because I wanted emoji.

## Add the Phases Of The Moon Calendar

Go to
[Google Calendar](https://calendar.google.com/)
> Settings > Add Calendar > Browse Calendars Of Interest, then select the Phases
Of The Moon. Once it is added to Other Calendars it can be deselected.

## Install npm and clasp

```shell
sudo apt install -y npm
sudo npm install -g @google/clasp
```

## Login

```shell
clasp login
```

This creates local HTTP server to receive the callback from Google
authentication so if your default browser is not Chrome, it may be best to
paste the URL the command prints out into Chrome.

## Copy settings

```shell
cp settings.js.sample settings.js
```

Edit the `settings.js` file and add details for your calendars.

## Create a Google Apps Script project

```shell
clasp create --title "moon-phases-calendar-sync"
```

Once the project has been created, an `appsscript.json` manifest file will have
been created by `clasp`. Copy the `appsscript.json.sample` file over it so that
the project will request access to the correct Google APIs.

## Push the project

```shell
clasp push
```

When prompted, confirm that you wish to push and overwrite the manifest file
that clasp has created.

## Run manually once to apply permissions

Go to [Google Apps Scripts](https://script.google.com/home), and click on the new
project that `clasp` has created. Ensure that `Code.gs` is selected on the left and
that the `SyncCalendarsIntoOne` function is selected, which can be found at the
top of the page, then click Run.

Google will pop up a "Google hasn’t verified this app" warning. Click the grey
`advanced` link at the bottom of the pop up, then click the grey `Go to
moon-phases-calendar-sync (unsafe)` link that appears further down.

Tick the `Select all` checkbox on the permissions page that appears next, then
click the `Continue` button at the bottom.

## Add a trigger

Select the Triggers tab on the left and click on the Add Trigger at the bottom
right. In the pop up window, select `SyncCalendarsIntoOne` as the function to
run, `Time driven` as the event source then choose `Day timer`. Finally, click
Save at the bottom.
