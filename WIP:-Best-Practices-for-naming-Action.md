# Best Practices for naming Actions

## Perspecitve

Just as there are different technologies and conceptual models for web development, there are different perspectives when programming tasks to perform specific instructions that differ from one another. Where one part of the program is interfacing with the network, another part is transforming data to be saved into a database. 

Once we have identified and separated our domains in our system we can begin to describe how these domains will interface with each other. We know that our system will expose certain APIs that the outside world will utilize, and we also know certain services will expose APIs that will interact with other services within our system but not with the outside world. Similar but different patterns will emerge once we begin to write the programs for these services.

The perspective that is adopted here is from the point of view of the service. How we define our services influences this perspective. For example, a FrontEnd application service may have domains like the following: component model, state management, and asynchronous effects. A BackEnd service may simply consists of APIs that validate incoming requests & route those requests to the appropriate services.

The interactions that we expose in our FrontEnd service component model are commands that are executed upon by other domains within the same service. These commands are said to be delegated by the service to the appropriate domain. From the component model perspective, the commands may be delegated to the state management domain in an imperative manner. But when a component command delegates to the asynchronous effects domain, like a network, the delegating service loses control on the possible outcome. In this manner, the service can only report on what has happened regarding the request.

Our service is composed of separate domains that are delegated tasks. As the programmer of this service, we are the delegator of these tasks. Once the domains have been identified & separated we must then take the steps to determine how the domains will interface with each other as we delegate tasks between them.

The following is one perspective to help the programmer to delegate between the domains.

## Action Types (AT)

There are two types of ATs:
* Commands
* Events

**Commands**  
Are in the imperial mood, in the commanding voice.  
The caller *wants something to happen*, with the expectation that it can also be *rejected*.

The imperative case is utilized when two separate domains interface with each other. One domains calls a command to complete a task and the other domain receives the instructions. 

For example, from the domains perspective, a component wants to submit a form, `submitForm`. This action is of the type Command, `SUBMIT_FORM`. The component interfaces with a separate service that will perform the task. The service interfaces with one or many components, which interface with one or many commands, such that it executes the command it is given.

**Events**  
Capture facts.  
Something has happened.

For example, from the service dommain perspective, an API call `getUsersRequested` emits an AT of `GET_USERS_REQUESTED`. When the API is fulfilled another event of `GET_USERS_SUCCEEDED` or `GET_USERS_FAILED` is emitted and appropriately handled by the listener. This asynchronous task receives a commmand to perform & the task emits a request to the network.

similar to  

**Affect**  
most commonly a verb that means to make a difference

**Effect**  
most commonly a noun that means the result of an action  
should be used to describe Asynchronous processes  
Action Name should describe a change that has happened in your system  



## Styling

1. &nbsp;Action Types are CONSTANT_CASE
    - avoids confusion between the spelling of the action type & what the reducer expects
2. &nbsp;


## GET

Generalization for all 'Reads' within the app regardless of internal or external requests.

**Action Creator Name** (in the imperial mood, in the commanding voice, wanting to happen):

**`get<NOUN>`**

* getUserName (`GET_<NOUN>_REQUESTED`)
* getSavingsAccount (`GET_<NOUN>`)
* getBookList
* getHistory
* getCurrentPrices

**Action Name**: `GET_<NOUN>` or `GET_<NOUN>_REQUESTED`(see API Calls below)

* GET_USER_NAME
* GET_BOOKLIST_REQUESTED
* GET_HISTORY
* GET_CURRENT_PRICES_REQUESTED


## API Calls

Key words for Action Names:
* get
* post
* put
* del (delete)
* ... http verbs

**Action Creator Name** (in the imperial mood, in the commanding voice, wanting to happen):

**`<verb><Noun>`**  

* createUser / createNewUser
* getBookListRequest
* deleteAccount
* updateAccount

**Action Name** (something has happened):

**`<VERB>_<NOUN>_REQUESTED`**

* POST_CREATE_USER_REQUESTED
* GET_BOOKLIST_REQUESTED
* DELETE_USER_REQUESTED
* PUT_ACCOUNT_REQUESTED

Associated **Action Names** (something has happened) with API calls are the following:

* `GET_<NOUN>_SUCCEEDED`
* `GET_<NOUN>_FAILED`
* `GET_<NOUN>_COMPLETED`

TIP:
- avoid using `Load` in favor of the specific http verb


## State Changes (Reducers)

Key words for Action Names:
* create
* insert
* delete
* update

**Action Creator Name** (in the imperial mood, in the commanding voice, wanting to happen):

**`<verb><Noun>`**

* updateWidget
* closePanel
* createAccount
* getBooklist
* updateProductPrice

TIPS:
- reducers should be pure functions
- avoid using verbs such as `add`, `change`, `enable` in favor of `update`

**Action Name**:

**`<VERB>_<NOUN>`**

* `UPDATE_PANEL`
* `INSERT_NEW_USER`
* `CREATE_ACCOUNT`
* `GET_BOOKLIST`
* `UPDATE_PRODUCT_PRICE`

TIPS:

- normalize data
- tree of reducers (like component tree)

## In Process

WIP