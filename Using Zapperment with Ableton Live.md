To use Zapperment with Ableton Live, you need to install a control surface.

You can download a zip file containing the control surface here:

- [zapperment-control-surface.zip](https://github.com/zapperment/zapperment/blob/master/packages/ableton-live/zapperment-control-surface.zip?raw=true)

The zip file contains a directory _Zapperment_ which you can copy over to the
_MIDI Remote Scripts_ directory of your local installation of Ableton Live.
Where this directory is located depends on your systen, please refer to the
[Ableton Knowledge Base](https://help.ableton.com/hc/articles/209072009-Installing-Third-Party-Control-Surfaces)
for details.

Once you have installed the control surface and restarted Live, you can select
the Zapperment control surface from the list in the preferences, under “Link
MIDI” > “Control Surface”:

[[/images/ableton-live-preferences.png|MIDI preferences in Ableton Live]]

Make sure you:

* Select the same MIDI interface that you have defined in the *.env* file of your backend as input
  (in the screenshot above, this is “IAC Driver (Bus1)”)
* Under “MIDI Ports”, below that same MIDI interface, select *Sync: On*, *Track: Off* and *Remote: Off* 

In the upper right-hand corner of the main window of Live, make sure *Ext* is turned on:

[[/images/ableton-live-preferences.png|MIDI preferences in Ableton Live]]
