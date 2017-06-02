# The list type

For all list schema you've set in config, vue-idb will give you some functionnality.
If you call a schema **tests**, all vuex getters will be called is**Tests**Loading or get**Tests**Count, all vuex actions will begin by **tests** and all mutation types by **TESTS**.

## Vuex getters

- isTestsLoading
- isTestsLoaded
- getTestsLast
- getTestsSelection
- getTestsSelectionCollection
- getTestsSelectionCount
- isTestsInSelection
- getTests
- getTestsSorted
- getTestsFiltered
- getTestsOriginal
- getTestsSelected
- getTestsCount
- getTestsIds
- getTestsSelectable

## Vuex actions

- testsSelect
- testsLoad
- testsAdd
- testsUpdate
- testsRemove
- testsSetSort
- testsSetFilter
- testsToggleSelection
