# Dependencies
The RESA uses the GISMO toolbox for MatLab (https://github.com/geoscience-community-codes/GISMO). The current scripts are written for use with the original GISMO (r362); however, changes to work with the newest GISMO will be added in the near future. For now, the older version is temporarily hosted here with permission. Two of the GISMO files have been updated (see notes at top of RESA code) and can be downloaded from the main page.

# RESA Retro
This script can be run directly in Matlab and can use data from a Winston Waveserver, irisFetch, or files in SAC, CSS, or generic binary format (additional file formats could be added). The parameters are hard-wired at the top of the script.

# RESA Cron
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

`disp('Script did not run successfully.')`

`disp(['Error: ' excep.message ' at line ' num2str(excep.stack(1).line)])`

`disp(['Current time: ' datestr(now) ' AKDT.'])`

`sendtochk = {'email@host.ext'};`

`sendmail(sendtochk,'Volcano RESA Failure',['RESA failed to successfully run at ' datestr(now) ' AKDT.' 10 10 'Error:  excep.message ' at line ' num2str(excep.stack(1).line)]);`

`end`

`exit`

`EOF`
