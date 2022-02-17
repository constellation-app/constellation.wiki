This page serves as a log to register any known issues with Constellation that either fall into the category of won't fix, or not a problem within Constellation applications' scope. The issue is to be logged, connecting the ticket and giving a brief design decision about why that issue was decided as being one that will not be fixed.

***

## Reduce/Remove lag when a graph has to redraw due to windowing changes [#59](https://github.com/constellation-app/constellation/issues/59)
### Decision:
A known issue which has not been fixed from the graphics library we are currently using.

## Map View Resize [#218](https://github.com/constellation-app/constellation/issues/218)
### Decision:
Very hard for normal use to encounter this issue as multiple resize attempts have to be queued for over 10 seconds to trigger the exception.

## Pop Up Message when Rest Server Started [#711](https://github.com/constellation-app/constellation/issues/711)
### Decision:
This is an edge case and a low priority fix. Given the pop up comes from Netbeans, there is also a chance of needing to fix this in the Netbeans source code.