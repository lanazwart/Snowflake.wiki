# Working with Time zones

## Overview 

Just as the Prime Meridian (Zero Longitude) flows through Greenwich, England, United Kingdom, the time in that region has historically been used as THE starting point for other time zones. 

Many times you will see a time or time zone listed using a code like GMT+3 or GMT-4. The first example, GMT+3 could be read as, "Whatever time it is in Greenwich, England, plus 3 hours." The second example, GMT-4 could be read as, "Whatever time it is in Greenwich, England, minus 4 hours."

But people who live in Ghana, the Gambia or Greenland might not like referring to their home time zone by comparing it to Greenwich, England. This is one of several reasons UTC was created. UTC is a less UK-centric way of talking about time even though GMT+0 and UTC+0 result in the same timestamps.  

UTC stands for Universal Time, Coordinated (or Universal Coordinated Time, if you prefer).

The same time zone as GMT+0/UTC+0 is sometimes also called Zulu Time. This is based on military parlance where the letter Z is referred to as "Zulu." **So Z is the same as UTC**.

_Note The Zulu people of KwaZulu-Natal actually happen to be in UTC+2._

## LTZ and NTZ
LTZ stands for Local Time Zone, and NTZ stands for No Time Zone. They are both time zone types in Snowflake that store date and time values: 

### TIMESTAMP_LTZ
* Stores time in UTC (Coordinated Universal Time) and adjusts it to the local time zone of the user querying the data. This is useful when you want to display data in the user's local time zone without storing time zone information.
### TIMESTAMP_NTZ
* Stores time as per the “wall clock” and ignores time zones in calculations. This is suitable when time zone information is irrelevant or not required.


## Format

![image](https://github.com/user-attachments/assets/33d76079-878d-4d7e-af1e-173e34a910aa)

YYYY means the 4-digit Year. 
MM means the 2-digit Month. 
DD means the 2-digit Day. 
HH is for the hour, usually on a 24 hour clock. 
MI is for the 2-digit Minutes past the hour. 
SS.SSS stands for 2-digit Seconds and 3-digit Milliseconds. 
+/- tells you the DIRECTION of OFFSET from UTC+0
HH:MI shows the offset hour and minute amount that the time represents from UTC. 

## Get current timezone SQL command
select current_timestamp() ;

### -7 hours 

All Snowflake Trial Account use "America/Los_Angeles" as the default. This may be because Snowflake was founded in San Mateo, California, USA.

## If no time zone available
When no time zone is captured, it's hard to know when the events actually happened. There are many possibilities. For example, any of the below scenarios could be true:

1. Datetime info was captured in the players' local time, but the time zone info was lost along the way. 
1. Datetime info was captured in the players' local time, but the data was converted to UTC before being made available to Agnie.
1. The game captured the datetime info in the server's default time, but the server's time zone information was lost along the way. 
1. The game captured the datetime info in the server's default time, but the data was converted to UTC before being made available to Agnie.
1. Some other capture and convert/loss scenario. 
 
## Convert time zones
Use this documentation https://docs.snowflake.com/en/sql-reference/functions/convert_timezone
![image](https://github.com/user-attachments/assets/2b59ac8d-1fb7-42ea-8821-bd3a382992da)

