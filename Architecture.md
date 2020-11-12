For this project I have implemented the Model-Adapter design pattern. This way, I make full use of TypeScript's static typing and object-oriented features to model data and I can abstract the APIs data format from the rest of the application components. By doing this, we are less likely to have unhandled exceptions every time an API changes its response and we can avoid having an application that is highly coupled to the backend.


## Principal elements
* **Component:** represents a piece of the UI. If the component is whether too big, to complex or can be reused by another components, it should be splitted into more components.
* **Page:** it is a special type of component, which represents an entry in the routing module.
* **Model: **interfaces and classes definitions which should be used to type data attached to UI components.
* **Adapter:** angular service with the specific responsibility of transforming the data received by the APIs into modeled objects that will be used throughout the application.
* **Service:** angular service created for different purposes, such as helper classes.
* **API service:** angular service that must be created to handle backend requests. If the method gets data that needs to be consumed in the upper layers, then it should make use of an adapter. It should not implement business logic.
* **Interceptor:** used to intercept HTTP requests/responses. For this challenge, I have created an interceptor for adding the token to the requests header. There could be more interceptors, for example, for handling responses errors.
* **Guard:** interfaces used to grant / deny routing permissions.