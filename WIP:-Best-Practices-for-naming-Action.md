# Best Practices for naming Actions

## Perspecitve

Just as there are different technologies and conceptual models for web development, there are different perspectives when programming tasks to perform specific instructions that differ from one another. Where one part of the program is interfacing with the network, another part is transforming data to be saved into a database. 

Once we have identified and separated our domains in our system we can begin to describe how these domains will interface with each other. We know that our system will expose certain APIs that the outside world will utilize, and we also know certain services will expose APIs that will be private to our system. Similar but different patterns will emerge once we begin to write the programs for these services.

The perspective that is adopted here is from the point of view of the service. How we define our services influences this perspective. For example, a FrontEnd application service may delineate domains through component models, state management, or asynchronous tasks. A BackEnd service may consists of APIs that validate incoming requests & route those requests to the appropriate services.

The interactions that we expose in our FrontEnd service component model are commands that are executed upon by other domains within the same service. These commands are said to be delegated by the service to the appropriate domain. From the component model perspective, the commands may be delegated to the state management domain in an imperative manner. But when a component command delegates to the asynchronous task domain, like a network, the delegating service loses control on the possible outcome. In this manner, the service can only report on what has happened regarding the request.

Our service is composed of separate domains that delegat tasks. As the programmer of this service, we are the delegator of these tasks. Once the domains have been identified & separated we must then take the steps to determine how the domains will interface with each other as we delegate tasks between them.

The following is one perspective to help the programmer to delegate between the domains.

## Events

* Capture facts
* Something has happened

### Types of Events

For example, from the service dommain perspective, an API call `getUsersRequested` emits an AT of `GET_USERS_REQUESTED`. When the API is fulfilled another event of `GET_USERS_SUCCEEDED` or `GET_USERS_FAILED` is emitted and appropriately handled by the listener. This asynchronous task receives a commmand to perform & the task emits a request to the network.

It is important to distinguish between the types of the events a domain may emit & for what purposes.  
It is also important to identify the types of subscribers to events & for what purposes.  

An event triggered by a user, such as `SIGNUP_FORM_SUBMITTED`, is different from an event that triggers a successful XHR response like `PRODUCT_FETCH_SUCCESSFUL`. An event triggered by a component, such as `HOME_PAGE_LOADED`, is different from an event that triggers `NORMALIZE_ARTICLE_LIST`. Not only are these examples of different types of events, each triggered event is in a different context.

Can you identify different types of events in your application?

Events should be able to be distinguished by their emitting context, and this difference should be made more explicit by their STYLING. 

Types of contexts that generate different events within an application may be:

* ***Business Events***
  * User triggered i.e. `INSURANCE_FORM_SUBMITTED`, `ARTICLE_DELETED`
* ***Application-Level Events***
  * Global/Page App i.e. `HOME_PAGE_LOADING`, `REDIRECT`, `APP_LOADED`
* ***EndPoint Events***
  * API state i.e. `FETCH_ARTICLE_SUCCESSFUL`, `BLOG_POST_UPDATE_FAILED`
* ***Task Events***
  * Data processing i.e. `VALIDATE_FORM_FIELD`, `PARSE_CSV_UPLOAD`

### Type of Subscribers

The fact that events are contemplated should logically lead to a Publisher/Subscriber model. A publisher should have no knowledge who the subscribers are, and vice-versa. Before we implement the details to our model we should distinguish between the types of subscribers & their `eventing` needs. The following is such a list of subscribers:

* Reducers
* Endpoints
* Pipelines/Workflows
* Tasks

#### Reducers

Reducers are pure functions that are responsible for updating application state. They subscribe to ANY EVENT in EVERY CONTEXT that will update the application's state.

#### Endpoints

Endpoints can be triggered by multiple contexts. A component, middleware, async effect library, all may trigger an endpoint. Therefore, an endpoint subcribes to any event that needs to perform XHR.

#### Pipelines/Workflows

A Pipeline is a collection of tasks that compose under a theme to accomplish a workflow. The workflow may be composed of sequentially and/or asynchronous tasks. A pipeline subscribes to any context that needs to accomplish a series of task, such as a user event that handles image uploads or a local storage read/write operation.

#### Tasks

A unit of work responsible for carrying out some computation, performing XHR, or serving as a proxy. Tasks are low-level functions that compose together to accomplish an objective. They subscribe to any context that directs them to perform their work.

## Working with Events: Best Practices

* minimize 1:1 pub/sub
* maximize 1:N pub/sub
* differentiate between evented contexts
* grammaticalize events per contexts & style them accordingly

## Actions

Actions are characterized as JS objects requiring a `type` key & an optional `payload` key. They `type` of an action should be used to express the context in which an action will be invoked. A dispatch to a reducer may look like `UPDATE_BLOG_POST`, `LOGOUT`, `REGISTER_USER`, etc..  



**Affect**  
most commonly a verb that means to make a difference (`command`)

**Effect**  
most commonly a noun that means the result of an action (`event`)

**Commands** 

Are in the imperial mood, in the commanding voice.  
The caller *wants something to happen*, with the expectation that it can also be *rejected*.

The imperative case is utilized when two separate domains interface with each other. One domains calls a command to complete a task and the other domain receives the instructions. 

For example, from the domains perspective, a component wants to submit a form. It will call a function named `submitForm`. This function emits an action of type Command, `SUBMIT_FORM`. The component interfaces with a separate service that exposes the Command and will perform the task. The service can interfaces with many components which call the `submitForm` function.

> why not have the component emit the `SUBMIT_FORM` command directly? Why call the `submitForm` function?
>
> Imagine three components that call the command directly, `SUBMIT_FORM`. This command is received by the service that handles the validation, processing & AJAX call. We now want to add another component that will need to submit a form. We check our form submission service and read the actions that the service exposes. 
>
> In redux, the function that will take and execute the command needs to be connected to the component through the  `mapDispatchToProps`. Import the function commands from the relevant function command index that lists all function commands pertaining to a specific domain. In this way the function command can be reused by any component without rewriting the function command inside each component.
>
> `{ type: SUBMIT_FORM, data }`



similar to  

Logging should use the event centric approach when reporting.

## Styling

1. &nbsp;Action Types are CONSTANT_CASE
    - avoids confusion between the spelling of the action type & what the reducer expects
2. &nbsp;Action Types are saved within their scope/domain (not necessarily a separate file)


# API Commands

As a general rule, naming of API commands should follow the verbs of the technology stack that will interact with the service. For example, if the service is interacting with a Redis database the verb that will be used to retrieve data from the service would be `get<NOUN>` (i.e. getPageIds). For a SQL database the equivalent would be `select<NOUND>` (i.e. selectOrderIds). And for HTTP requests, `get<NOUN>` (i.e. getInventoryList).

The API commands are called from within the service and in the imperial mood to indicate that the two services are directly connected. If there were an intermediary between the services, like a queue, then the API commands would take the verbs associated with the getters & setters of the queue.



## Redis

Key words for Actions:

* get
* set
* … verbs

**Action Creator Name** (in the imperial mood, in the commanding voice, wanting to happen):

**`<verb><NOUN>`**

* getUserName
* setSavingsAccount
* getBookList
* setHistory
* getCurrentPrices

**Action Name**: `GET_<NOUN>`

* `GET_USER_NAME`
* `GET_BOOKLIST`
* `SET_HISTORY`
* `GET_CURRENT_PRICES`



## HTTP

Key words for Actions:
* get
* post
* put
* del (delete)
* ... verbs

**Action Creator Name** (in the imperial mood, in the commanding voice, wanting to happen):

**`<verb><Noun>`**  

* getUser
* postCreateUser
* deleteAccount
* putAccount

**Action Name**

**`<VERB>_<NOUN>`**

* `POST_CREATE_USER`
* `GET_BOOKLIST`
* `DELETE_USER`
* `PUT_ACCOUNT`



## Postgres

Key words for Actions:

* select
* update
* insert
* delete (del)
* … verbs

**Action Creator Name** (in the imperial mood, in the commanding voice, wanting to happen):

**`<verb><Noun>`**

* selectInventoryList
* insertNewUser
* updateOrderForm

**Action Name**

**`<VERB>_<NOUN>`**

- `SELECT_INVENTORY_LIST`
- `INSERT_BOOKLIST`
- `DELETE_USER`
- `UPDATE_ACCOUNT`



# State Changes (Reducers)

Key words for Action Names:

* select
* insert
* update
* delete

**Action Creator Name** (in the imperial mood, in the commanding voice, wanting to happen):

**`<verb><Noun>`**

* updateWidget
* updatePanel
* createAccount
* getBooklist
* updateProductPrice

**Action Name**:

**`<VERB>_<NOUN>`**

* `UPDATE_PANEL`
* `INSERT_NEW_USER`
* `CREATE_ACCOUNT`
* `GET_BOOKLIST`
* `UPDATE_PRODUCT_PRICE`

TIPS:

* reducers should be pure functions
* avoid using verbs such as `add`, `change`, `enable` in favor of `update`
* normalize data

- tree of reducers (like component tree)

Note:

The concept of `create` is absent in the reducers since the reducer values are initialized/created at run-time.



# Logging

Logging naturally follows the event centric perspective of capturing facts. Actions executed are logged in the past tense. 



## Redis

Key words for Actions:

- get
- set
- … verbs

Action Logging

* `SET_HISTORY_SUCCEEDED`
* `GET_NAMES_REQUESTED`
* `GET_INVENTORY_LIST_FAILED`
* `SET_PAGE_ID_SUCCEEDED`



## Postgres

Key words for Actions:

- select
- update
- insert
- delete (del)
- … verbs

Action Logging

* `SELECT_INVENTORY_LIST_REQUESTED`
* `INSERT_BOOKLIST_FAILED`
* `DELETE_USER_SUCCEEDED`
* `UPDATE_ACCOUNT_COMPLETED`



## HTTP

Key words for Actions:

- get
- post
- put
- del (delete)
- ... verbs

Action Logging

* `POST_CREATE_USER_REQUESTED`

- `GET_BOOKLIST_SUCCEEDED`
- `DELETE_ORDER_FAILED`
- `PUT_USER_COMPLETED`
