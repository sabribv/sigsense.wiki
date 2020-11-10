## Principal elements:
* Component: represents a piece of the UI. If the component is whether too big, to complex or can be reused by another components, it should be splitted in more components.
* Page: it is special type of component, which in most cases represents an entry in the routing module.
* Model: interfaces definitions which should be used to type data attached to UI components. There should not be models associated to APIs responses, since it may lead to unexpected errors whenever the backend changes it responses definition.
* Service: angular service created for different purposes, such as helper classes.
* API service: angular service that should be created to handle backend requests. Data manipulation should no be done here.
* Adapter: angular service with the specific purpose to act as a middleware between one or more API service and UI components. Ideally, components should interact with the backend through an adapter, which is responsible for data manipulation and business logic.
* Interceptor: used to intercept HTTP requests/responses.
* Guard: interfaces used for granting/declining routing permisions.

## Workflow

![UI Workflow](https://github.com/sabribv/sigsense/blob/master/docs/UI%20Workflow.png)