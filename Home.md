Welcome to the RESA wiki!

The RESA was designed to alert users to sequences of repeating events that sometimes occur during volcanic activity. These sequences may precede eruptions, so the RESA was created to provide automatic early detection and short-term warning of possible eruptions. However, the RESA is capable of detecting and alerting on any type of repeating activity, including that sometimes preceding landslides/avalanches and repetitive small explosions.

The idea behind the repeating event sequence alarm (RESA) is to use a standard detector (e.g., STA/LTA) to find events and then apply a correlation-matching algorithm to identify repeating event sequences. Once a sequence has been identified in progress on a minimum number of stations, an alert notification (email or text) is sent to specified recipients. This procedure can also be followed for a “level 2” alert that notifies of an increase in event rate. Notifications are also sent when a sequence event rate drops below the minimum requirements and is deemed to have ended. The alarm runs periodically on a chosen time interval.


# How to Use

## RESA Retro
This script can be run directly in Matlab and can use data from a Winston Waveserver, irisFetch, or files in SAC, CSS, or generic binary format (additional file formats could be added). The parameters are hard-wired at the top of the script.

## RESA Cron
This script was designed to be run as a cron job. It reads in parameters from a text file and saves template waveforms and other necessary information to additional files.

Currently, I have the cron jobs running via a bash script in the following format. Note that lines which write out the times are optional as are the lines pertaining to error messaging.

`#! /bin/bash`

`/Applications/MATLAB_R2016b.app/bin/matlab -nodesktop -nodisplay -nosplash <<EOF`
`disp(['Current time: ' datestr(now) ' AKDT.'])`
`try`
`paramfile = '/Users/username/Documents/Alarm_folder/Parameters/volcano.txt';`
`RESA_cron`
`disp(['Current time: ' datestr(now) ' AKDT.'])`
`catch excep`
`setpref('Internet','E_mail','volc_eventseq.alarm@host.ext');`
`disp(' ')`
`disp('Script did not run successfully.')`
`disp(' ')`
`disp(['Error: ' excep.message ' at line ' num2str(excep.stack(1).line)])`
`disp(['Current time: ' datestr(now) ' AKDT.'])`
`sendtochk = {'email@host.ext'};`
`sendmail(sendtochk,'Volcano RESA Failure',['RESA failed to successfully run at ' datestr(now) ' AKDT.' 10 10 'Error: ' excep.message ' at line ' num2str(excep.stack(1).line)]);`
`end`
`exit`
`EOF`
