# The biglist type

For all biglist schema you've set in config, vue-idb will give you some functionnality.
If you call a schema **tests**, all vuex getters will be called is**Tests**Loading or get**Tests**Count, all vuex actions will begin by **tests** and all mutation types by **TESTS**.

## Vuex getters

- isTestsLoading
- isTestsLoaded
- getTestsLast
- getTestsSelection
- getTestsSelected
- getTestsSelectionCollection
- getTestsSelectionCount
- isTestsInSelection
- getTests
- getTestsInfinite
- getTestsPage
- getTestsCount
- getTestsNbPages
- getTestsLimit
- getTestsThinking

## Vuex actions

- testsSelect
- testsLoad
- testsLoadResponse
- testsAdd
- testsUpdate
- testsRemove
- testsSetSort
- testsSetFilter
- testsToggleSelection
- testsSetInfinite
- testsSetPage
- testsSetCount
- testsSetLimit
