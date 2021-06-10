This page serves as a log to register any known issues with Constellation that either fall into the category of won't fix, or not a problem within Constellation applications' scope. The issue is to be logged, connecting the ticket and giving a brief design decision about why that issue was decided as being one that will not be fixed.

***

## Map View Resize [#218](https://github.com/constellation-app/constellation/issues/218)
### Decision:
Very hard for normal use to encounter this issue as multiple resize attempts have to be queued for over 10 seconds to trigger the exception.

## Pop Up Message when Rest Server Started [#711](https://github.com/constellation-app/constellation/issues/711)
### Decision:
This is an edge case and a low priority fix. Given the pop up comes from Netbeans, there is also a chance of needing to fix this in the Netbeans source code.