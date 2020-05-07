## This testing guide something I put together for the EssayJack team. Leaving it here for reference.

This is a guide to testing in our current test environment. For more information on testing, in general, please check out the [appendix](#appendix)

# Cypress
Main purpose is for end-to-end testing. 

### When to use
Create a Cypress test when testing UX critical flows such as:
1. App signup/signin
2. Subscription and payment
3. Core functionality like the essay editor

### When you are not sure
- if you want to test the presence of a UI element, use a [component test](#component-ui-testing)
- if you want to test whether your button caused data to update, test the [reducer](#testing-reducers)
- if you want to test whether interacting with your element triggered the correct action, test the [action creator](#testing-action-creators)

### Folder structure and test placement
- Cypress tests can be placed `ejb/frontend/cypress/integration`
- Our cypress tests are organised in different folders based on `roles` and specific `lti` institutions

#### Examples of where to put your tests:

| Feature description                   | Directory to place test file                |
| --------------------------------------|---------------------------------------------|
| Feature created for `educators`       | `ejb/frontend/cypress/integration/educator` |
| Feature affects users with _any_ role | `ejb/frontend/cypress/integration/global`   |

### How to run cypress tests
- `bin/run_cypress`

### Documentation reference
- [Adding your first test](https://docs.cypress.io/guides/getting-started/writing-your-first-test.html#Add-a-test-file)
- [Cypress best practices](https://docs.cypress.io/guides/references/best-practices.html)

# Jest
We use [Jest](https://jestjs.io/) for unit testing certain things in our code:
1. action creators
2. reducers
3. component UI

### How to run jest tests
- `cd frontend`
- `yarn test`

### Naming and placement of tests examples
| File to test        | Test file name | Placement of test file |
| ------------------- |:--------------:| -----------------------|
| /features/main_dashboard/actions.js  | /features/main_dashboard/actions.unit.test.js  | right next to `file to test` |
| /features/main_dashboard/reducers.js | /features/main_dashboard/reducers.unit.test.js | right next to `file to test` |
| /components/datagrid/Datagrid.js | /components/datagrid/Datagrid.unit.test.js | right next to `file to test` |

## Testing action creators

From the Docs:
> When testing action creators, we want to test whether the correct action creator was called and also whether the right action was returned


### Documentation reference
- [Spike PR](https://github.com/EssayJack/ejb/pull/1471/commits/748dc60b4236c0100095955ccaff3d3f9a31dade) to reference.
- Testing docs: https://redux.js.org/recipes/writing-tests#action-creators

## Testing reducers

> A reducer should return the new state after applying the action to the previous state, and that's the behavior tested

### Documentation reference
- [Spike PR](https://github.com/EssayJack/ejb/pull/1471/commits/748dc60b4236c0100095955ccaff3d3f9a31dade)
- Testing docs: https://redux.js.org/recipes/writing-tests#reducers

## Testing Regular Component (UI)

We use shallow `rendering of components` and `snapshots` to test UI elements.

### Documentation reference
- [Spike PR](https://github.com/EssayJack/ejb/pull/1471/commits/8b3f77044315f44317a0124f7395d46b3665e276)
- Testing docs: https://redux.js.org/recipes/writing-tests#components

## Testing connected components

A connected component is one that is output from the `connect` function of the `react-redux` library. In order to test the unwrapped component, you must first export it on it's own.

### Documentation reference
- [Spike PR](https://github.com/EssayJack/ejb/pull/1533/files)
- Docs for `connect`: https://react-redux.js.org/api/connect

# Appendix
### General Unit Testing best practices
- [Four-Phase Test](https://thoughtbot.com/blog/four-phase-test) by Thoughtbot