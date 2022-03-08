This page serves as a log to register any known issues with Constellation that either fall into the category of won't fix, or are not a problem within Constellation applications' scope. The issue is to be logged, connecting the ticket and giving a brief design decision about why that issue was decided as being one that will not be fixed.

***
## Runtime error when opening the Table View or Data Access View in Release >= 2.5 [#1638](https://github.com/constellation-app/constellation/issues/1638) [#1656](https://github.com/constellation-app/constellation/issues/1656)
### Decision
This is caused by older file paths in the users cache (these became old as a result of a code refactor done to the aforementioned views). The constellation install files contain a reset.bat (windows) or reset.sh (linux) which can be run to delete the cache files which will correct this error.

## Reduce/Remove lag when a graph has to redraw due to windowing changes [#59](https://github.com/constellation-app/constellation/issues/59)
### Decision:
A known issue which has not been fixed from the graphics library we are currently using.

## Map View Resize [#218](https://github.com/constellation-app/constellation/issues/218)
### Decision:
Very hard for normal use to encounter this issue as multiple resize attempts have to be queued for over 10 seconds to trigger the exception.

## Pop Up Message when Rest Server Started [#711](https://github.com/constellation-app/constellation/issues/711)
### Decision:
This is an edge case and a low priority fix. Given the pop up comes from Netbeans, there is also a chance of needing to fix this in the Netbeans source code.