
# Why Redux? #

* The major problem with the non redux like state of affairs is that there's no dedicated, central, place to store and retrieve states. 

* The state is spread out all over your app. Often we find ourselves in situations where state is mutable, and where multiple actors in our system need to be addressed in case state changes.  

* We have multiple solutions for these problems, such as Singletons, KVO, Bindings, Notifications, Closures, Delegation, and more.  

* Apps built using such a non redux like implementation often end up with a lot of complexity around state management and propagation.  

* We need to use callbacks, delegations, Key-Value-Observation and notifications to pass information around in our apps and to ensure that all the relevant views have the latest state.  
		 		
* However this often ends up in spaghetti code

# What is Redux? #

 It is a ****Unidirectional state management paradigm****. It is surprisingly simple, and therefore even more surprisingly powerful.

## **State** ##

* State does not exist anywhere but one single store. 

* Views and view controllers do not manage their own state — they only ask the store to update (via actions), and they deterministically update their interface whenever state has changed to visually represent it.

## **Action** ##

* They are, fundamentally, requests to update state.

* In a nutshell, actions are events with/without data  intending to perform an task.

* When they are dispatched to the store, the reducer is called to take in the prior state and the action, and it spits out a new state. 

* The store then replaces its state with the new state and updates subscribers — views / view controllers.

## **Reducer** ##

* Reducer — a pure function that is given an old state and an action, and it returns a new state that’ll replace the old one in the store. 

* The reducer is literally just a pure function, making unit testing a breeze. 

* It can be broken down into sub-reducers to tidy code per sub-state.

* It **contains no asynchronous or external calls**, and has no side effects.

## **Store** ##

Store — contains the state, receives actions, uses the Reducer to replace the state, and fires off the new state to subscribed views.This makes Redux very simple, predictable and easy to reason about.

## **Subscribers** ##

* Subscribers/Views/ViewControllers — subscribe to the store to receive new state when it’s updated. 

* Views/ViewControllers simply visualize state exactly as it’s received from the store. 

* They don’t manage their own state in any capacity.

## **Action Creators/Sagas** ##

* They are the middleware library that handles side effects in your redux app.

* you can test your asynchronous flows easily and your actions stay pure. 

* They are dispatched and can run asynchronous code that eventually may dispatch an action.

