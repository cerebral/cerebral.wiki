# Async action in not wrapped in an array
> TypeError: actionFunc.apply is not a function

This error is caused when cerebral runs into an object where a function is expected in a signal's list of actions.

### Example
```javascript
   // In the examples below fetchStaffList is an async action 
   // Both of the signal declarations below will cause this error

   cerebral.signal('staffListRequested', fetchStaffList, { success: [saveStaffToCache] })

   cerebral.signal('staffListRouted', ...[
      checkStaffList, {
         stale: [fetchStaffList, { success: [saveStaffToCache] }],
         fresh: [],
         fetching: []
      }
   ]);
```
### Fix

```javascript
   // Wrap async actions in an array

   //                                    |-------------------------------------------------|
   // Top level async actions            v                                                 v
   cerebral.signal('staffListRequested', [ fetchStaffList, { success: [saveStaffToCache] } ])

   cerebral.signal('staffListRouted', ...[
      checkStaffList, {
         
         // Nested async actions
         //       |-----------------------------------------------|
         //       v                                               v
         stale: [ [fetchStaffList, { success: [saveStaffToCache] }] ],
         fresh: [],
         fetching: []
      }
   ]);
```

# Output path was called without arguments
> There is no output of action "someAction" in signal "someSignal". It should have []