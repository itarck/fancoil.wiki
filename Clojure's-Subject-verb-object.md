- Clojure as a natural language
	- After using clojure for a while, I think clojure is a lot like natural language. clojure puts concepts inside words. A sentence in natural language consists of a subject, a verb and an object. So what are the subject, verb and object of clojure?
- Object is immutable value
	- The object is immutable value, which is the most unique feature of clojure compared to other programming languages. The object is passive and immutable.
- Verb is function
	- The verb is a formal function. A complex variation can have a composition of simple variations.
	- A multi-method function is a polymorphism, which means that it is an abstract verb that can cope with similar inputs.
- Subject is identity
	- Subjects have the illusion of life.
	- Subjects may include attributes, internal state and external dependencies. Attributes are immutable data. Internal state is encapsulated in atom and needs to be accessed with @. External dependencies are saved as keywords or references.
	- If a hashmap is used to represent a identity, we call it a identity core.
- Sentence is function call
	- clojure is a functional language, so sentences start with a verb.
	- Verb-Object sentence type: the subject-free sentence type is simple. This sentence has no side effects, and such verbs are pure functions.
	- Verb-Subject-Object sentence type: the verb makes the subject change, so it has side effects; this function is the impure function. Sometimes the function is also followed by a "! " sign.
	- The second sentence type is much more complex than the first one. So the complexity of the system depends mainly on the size of the subject and the management of the Verb-Subject-Object.
- Verb-subject binding: the "Homies" design pattern
	- Homies is a design pattern that binds the subject identity core and the subject function together. In purpose, homies is the same as an OO object.
	- Homies is implemented via multi-fn, a function with an implicit subject identity core.
	- It has three life times, function definition, formal implementation, and identity core injection.
	-
	  ``` clojure
	  	  (defmulti base/subject (fn [core method & args] method))
	  	  
	  	  (defmethod base/subject :method-xxx
	  	  	[core _method & args]
	  	  	...)
	  	  
	  	  (defmethod ig/subject :system/subject
	  	  	[_ config]
	  	  	(let [core (init-from config)]
	  	      	(partial base/subject core)))	
	  ```
- The difference between "Homies" and OO "Object"
	- Homies does not extend capabilities by inheritance, but by requiring a file containing  defmethods.
	- Homies do not find functions by type of Subject, but by dispatching functions, and dispatch values can be multiple.
	- homies are only generated and managed through the system