The new paradigm that we would like to use is to allow the user to chose a time advancement option and a data displayed option using "friendly" terms.

* Time Advancement
  * Time Interval (ex: 1 Month, 8 days, or 10 years)
  * Data Values (go to the next data point, which may be seconds away in real time or decades away)
* Data Displayed
  * Snapshot - a single moment in time. The data displayed is only values that match the exact or near exact moment in time of the current frame. For data with a start & stop date, this would be any data whose start & stop range includes the current time. For data with a single date value, this would be only data whose time value matches the current frame.
  * Data Range
      * Cumulative - show all data from the animation start time to the current frame time. Single value and start/stop valued data would be shown equally
      * Trailing - show data from the previous X amount of time to the current frame time. Ex: Show the trailing 12 months or trailing 24 hours, etc... This is independent of the time advancement type or amount. Single value data would be shown if the time value was included in the trailing range. Start/Stop valued data would be shown if the trailing range and their start / stop range intersect.
      * Snapped (????) - **Only available when using Time Interval advancement** - just like Trailing except that the trailing range is **locked** to the Time Interval advancement value. This means that if the Time Interval advancement is set to 1 month, then the data range shown is the current time up to but not including exactly 1 month previous data. The same rules used in the Trailing option for single value vs start/stop valued data would apply here.


Below is a table showing the possible option combinations

<table>
<tr>
<th>Time Advancement</th><th>Data Display</th><th>Comments</th>
</tr>
<tr>
<td>Data Values</td><td>Snapshot</td><td>Should be default for a single layer with a values list</td>
</tr>    
<tr>
<td>Interval</td><td>Snapshot</td><td>This option should really be avoided unless you know what you are doing</td>
</tr>    
<tr>
<td>Data Values</td><td>Cumulative</td><td></td>
</tr>    
<tr>
<td>Interval</td><td>Cumulative</td><td></td>
</tr>    
<tr>
<td>Data Values</td><td>Trailing</td><td>not possible with current playback options</td>
</tr>    
<tr>
<td>Intervals</td><td>Trailing</td><td>a more elegant interface than the current `ranged mode`</td>
</tr>    
<tr>
<td>Intervals</td><td>Snapped</td><td>This should be the default for a single layer with range/resolution information and a very safe default when adding additional layers</td>
</tr>    
</table>