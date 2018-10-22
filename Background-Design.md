Background scripts listen to chrome events to update achievement progress.

These modules have been implemented:
- [achievement](#module-achievement)
- [trigger](#module-trigger)
- [plugin](#module-plugin)
- [condition](#module-condition)

## Module achievement
### Class Achievement
#### 1. Constructor

An achievement must include an unique title and a long description which describes how this achievement can be earned. An array of goals can be included to specify how many steps in this achievement (default `goals = [1]` which means the task only needs to be done once). An achievement example: 
```javascript
    new Achievement({
        title: 'Early Bird',
        description: 'Open a page between 4:50 and 5:10 in the morning for <goal> consecutive days',
        goals: [2, 7, 30]
    })
```
The progress to earn achievements is divided into steps corresponding to how many goals are reached (eg, there are 4 steps in the above example). Users reach a new tier for each passed step. The first earned tier can be specified by `firstTier` argument passed to Achievement constructor (default `BRONZE`) and the next tiers follow this order:
BRONZE &rarr; SILVER &rarr; GOLD.

There is also an argument named `hidden` which is a boolean (default `false`) indicating whether to show this achievement to users.

#### 2. Getters
 - `title`: The unique short description
 - `description`: Long description which describe how this achievement should be earned
 - `goals`: List of goals to reach
 - `goal`: Current goal
 - `goalReached`: Which goals have been reached
 - `done`: Current progress. Current goal changes if `done >= goal`
 - `earned`: Is the achievement completed
 - `step`: Current step
 - `tier`: Current tier
 - `tiers`: Available tiers
 - `state`: Preserved for [plugins](#module-plugin) to use

#### 3. Public methods
 - `progress()`: Increment `done` member variable
 - `reset()`: Set `done` to `0`
 - `plug(plugin)`: Register a [plugin](#module-plugin)
 - `beforeProgress(callback)`: Register callback to call before progressing achievement
 - `afterProgress(callback)`: Register callback to call after progressing achievement
 - `beforeReset(callback)`: Register callback to call before reseting achievement
 - `afterReset(callback)`: Register callback to call after reseting achievement
 - `subscribe({ trigger, condition, type })`: Listen to [trigger](#module-trigger)/events. `type` can be `PROGRESS` or `RESET` corresponding to what action should be taken when the trigger happens and the [condition](#module-condition) (which is a bool-return func) is met.
 - `unsubscribe({ trigger, type })`: Remove the associated callback for the `trigger` and `type`
 - `unsubscribeAll()`: Stop listening to all registered triggers
 - `with({ trigger, condition, type })`: `subscribe` alias

### Function achieve
Create an Achievement instance. Achievement constructor alias.

### Function createDefaultAchievements
Returns a list of default achievements for users.

## Module trigger

Triggers consist of all chrome events and combinations of these. All triggers must have methods `addListener` and `removeListener` to register and unregister callbacks. There are 4 helpers to create trigger combination:

- `any(...triggers)`: Callback is called when any of these triggers occurs
- `all(...triggers)`: Callback is called only when all of these triggers occur at least once
- `chain(...triggers)`: Callback is called only when all of these triggers occur in the specified order
- `conditional(trigger, condition)`: Callback is called when the trigger occur and the condition is met

## Module plugin

A plugin adds and tracks more information for achievements. Plugins usually provide condition definitions related to tracked information. Currently only one plugin is implemented

### 1. lastDoneTime

Track the last time the achievement is progressed. This plugin provides these conditions: 
- `oncePerDay(a)`: The achievement should be progressed once a day
- `consecutiveDay(a)`: The times the achievement progresses should be on consecutive days
- `betweenTime(t1, t2)(a)`: The time the achievement progresses should be between `t1` and `t2`
- `afterTime(t)(a)`: The time the achievement progresses should be after `t`
- `beforeTime(t)(a)`: The time the achievement progresses should be before `t`

*Note: a = achievement*

## Module condition

A condition is a function which returns `true`/`false`. There are some helpers to make combinations of conditions:
- `pass(condition)`: returns `true` if the condition returns `true`. Do nothing helpful, exists because of `fail` exists
- `pass.any(...conditions)`: returns `true` if any condition returns `true`
- `pass.all(...conditions)`: returns `true` if all conditions returns `true`
- `fail(condition)`: returns `true` if the condition returns `false`
- `fail.any(...conditions)`: returns `true` if any condition returns `false`
- `fail.all(...conditions)`: returns `true` if all conditions returns `false`