# General terms		
[![ontology](http://cocovila.github.io/img/wikipics/ontology.jpg)  ](http://cocovila.github.io/img/wikipics/ontology.jpg) 
## Object	
An object denotes an entity (individual, element) of the domain of interest	
   
## Class (Concept)	
A class (concept) denotes a set of objects with common characteristics.	 
  
##  Composition of classes
[Classes](#class-concept) can be composed of other classes, thereby establishing a compositional relationship between the enclosing [class](#class-concept) and its embedded [classes](#class-concept). Compositional relationship between [classes](#class-concept) is also commonly known as a „has_a“ relationship or “part_of” relationship.
	   
##  Inheritance of classes	
[Classes](#class-concept) can be derived from one or more existing [classes](#class-concept), thereby establishing a hierarchical relationship between the derived-from classes (base classes, parent classes or superclasses) and the derived class (child class or subclass). The relationship of the derived class to the derived-from classes is commonly known as an „is-a“ relationship.
	   
## Conceptualization	
A conceptualization is an intentional semantic structure that encodes implicit knowledge constraining the structure of a piece of a domain. 
	   
## Specification of conceptualization
A specification of conceptualization is a description of conceptualization in some (inc formal) language. (It is a description of a set of concepts of a piece of a domain in some language.)	   

## Domain model
A domain model represents a vocabulary and concepts of a problem domain. It also identifies the relationships among all the entities within the scope of the problem domain, and commonly identifies their attributes. It may also represent information about computability. 
	   
##  Application model	
An application model is a representation of a software system using concepts of a particular domain model.	 
  
## Visual language	
A visual language is a system of communication using visual elements.	 

# Terms related to the CoCoViLa system 		   
## Package	
A package is a domain model represented as a collection of source code of Java classes (inc metaclasses and visual classes) and schemes, expert system knowledge bases, XML descriptions of metadata of the package and visual classes, Java Libraries prepared for solving problems of a particular domain.	
   
## Scheme (Application diagram)	
A scheme is a specification of conceptualization in a graphic language and a graphic representation of an application model. A scheme contains diagram elements and depicts the connections between instances of visual classes used in an application. A scheme can always be translated into a metainterface. The scheme is used also as an environment of communication with the application – for controlling its execution and displaying results. 	   

## Application	
An application is an automatically constructed program from a metainterface for performing tasks of a software system. It may read and modify values related to the scheme.	   

## Diagram element	
A diagram element is a part of a scheme. Diagram elements may be images, connection lines, textual elements and backgrounds. 
   
## Textual element	
A textual element depicts a text in a scheme.	
   
## Background	
A background depicts a background image or color for a scheme.	
   
## Connection line	
A connection line is a line drawing that graphically represents the connection between the pair of ports. 	   
## Image	
An image is a graphic representation (or symbol) used for denoting a visual class and communicating with a user.	
   
## Icon	
An icon is a graphic symbol that is used for denoting a visual class on a toolbar. It is an attribute of a visual class.
	   
## Connection
A connection represents a binding relation in a metainterface through ports. The connection can be visually represented by a connection line in a scheme.	
   
## Metainterface 	
A metainterface is a specification of conceptualization represented in the textual specification language. It includes definitions of variables, constants, and relations. It is used to facilitate automatic composition of an application.

A metainterface can be automatically generated from the given scheme. A metainterface has a name and may inherit properties from another metainterface.	   

## Metaclass 	
A metaclass is a Java class that includes a metainterface as a comment. The metaclass may contain Java methods that are the realizations of relations described in the metainterface. 	   

## Java class	
A fundamental concept of Java programming language.	
   
## Daemon 	
A daemon is a Java class that describes a thread that can be started by a user, if it is needed. Daemons enable one to develop flexible interfaces to simulation programs. 
	   
## Visual class	
A visual class is a metaclass extended with image, ports and fields. It has attributes like VisualClassName, Description, IsClassRelation and Icon.
	   
## Port	
A port is used to create a connection between a pair of visual classes and a binding in a metainterface. A port can have an image for its visual representation. A port has attributes like PortName, PortType, PortArea (connected), StrictPort. A port is related also to a variable in a metainterface.
	   
## Multiport	
A multiport is a port that is used when more than one variable in a metainterface needs to be bound via a port. Multiports define the structure of an alias that was postponed in a metainterface.
	   
## Relation Class	
A relation class is a visual class that connects exactly 2 ports (i.e. creates 2 bindings in a metainterface).	  
 
## Field	
A field is a part of a visual class that can be used for displaying and modifying a value of a variable of an instance of the visual class in a scheme.
A field has attributes like FieldName, FieldType. 	

 
# Terms related to the  metainterface (a specification of conceptualization)		   
## Variable	
A variable is a symbolic name associated with a value and whose associated value may be changed. Variables can have the following types: Java types, metaclasses, void, any. They participate in relations.	   
## Constant	
A constant is a value that, unlike a variable, cannot be re-associated with a different value. Constants can participate in relations. 
	   
## Relation	
A relation is a specification showing how to derive values of some variables from the values of other variables. 	   
## Structural relation	
A structural relation is a relation between variables (or tuple of variables) specified by an alias variable in a metainterface. 	   
## Alias (variable)	
Alias (represented by alias variable) is used to create a structure with several variables (i.e. structural type). An alias variable can only be used on the specification level and during code generation aliases are rewritten into corresponding Java syntax as arrays. Alias variables can represent lightweight structures containing only variables of the same type, but also may have complex structure containing other aliases. Another feature of aliases is the possibility to postpone the definition of the structure of an alias by using wildcards.
	   
## Wildcard	
Wildcards are used in a metainterface for defining structural relations before knowing how many and which elements will be used.
	   
## Equation	
An equation is a relation that defines one or more functional dependencies that solve functions for variables bound by the equation.	 
  
## Binding	
A binding is an equality relation (equation) between two variables.
	   
## Axiom	
An axiom is a relation that specifies functional dependencies between variables. 	   
Realization of an axiom	A realization of an axiom is a realization of a functional dependency defined by an axiom by a Java method. 
	   
## Task	
A task is an axiom that does not have given realization. It specifies a computational problem that needs to be solved. Values of inputs are assumed to be given. If output variables of a task are computable from (possibly empty) list of inputs, a task is solved. 
	   
## Axiom with realization	
An axiom with realization is an axiom that has given realization.	 
  
## Simple axiom	
A simple axiom is an axiom with realization that specifies functional dependency with a possible empty list of input variables and a list of output variables. 	  
 
## Subtask	
A subtask is a task that is an input of an axiom.	
   
## Subtask axiom	
A [subtask](#subtask) axiom is an axiom with realization that specifies a higher order functional dependency, where one or more subtasks are specified in the list of inputs of the axiom. The axiom can be used only if all the subtasks are solvable.

A subtask axiom is used to construct loops, branching or recursion, whose control parts are given in the realization of a functional dependency.	 
  
## Solvable subtask	
A solvable subtask is a subtask for what it is possible to automatically find an algorithm of computing its output variables from given input variables.
   
## Dependent subtask axiom	
A subtask is called dependent, if the computations inside a subtask can depend on the context (specification) where a subtask is specified.	
   
## Independent subtask axiom	
A subtask is called independent, if the computations inside a subtask do not depend on the context (specification) where a subtask is specified. 
	   
	 
 
