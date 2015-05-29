All software components developed in CoCoViLa are in essence Java classes, but they have extensions. In CoCoViLa, in order to describe the behavior of a component, one has to annotate component's Java class with a metainterface. Java class supplied with a metainterface is called a metaclass. Metainterface is a textual specification of a model of a component. It contains information about computability of variables occuring in the model. For defining a metainterface of a component, the specification language is used.
The metainterface specification is enclosed in Java comment symbols /*@...@*/, thus visible to CoCoViLa, but ignored by the Java compiler.

    class Foo {
     /*@ specification Foo {
        …
     }
     @*/
    }

# Metainterface specification

    MetaInterface ::= 'specification' SpecClassName [InheritanceDecl] '{' Specification '}'

A metainterface starts with the specification keyword followed by the  SpecClassName which should conform with the name of a corresponding Java class.

A specification consists of a number of statements, separated by a semicolon.

    Specification ::= Statement ';' [Specification]
    Statement ::=  VariableDecl | ConstantDecl | Binding | Valuation | Axiom | Alias | Equation

# Variables

    VariableDecl ::= ['static'] Type IdentList
    IdentList ::= Identifier [',' IdentList]

    Type ::= JavaType | SpecClassName | 'void' | 'any'
    JavaType ::= JavaReferenceType | PrimitiveType
    Identifier ::= Letter(Letter|Number|'_')*

    Variable ::= Identifier | Variable'.'Identifier
    VariableList ::= Variable [',' VariableList]