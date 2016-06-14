# Smalltalk Style Guide

## Table of Contents
1. [Classes](#classes)
1. [Messages](#messages)
1. [Blocks](#blocks)

## Classes
<a name="classes--naming"></a><a name="1.1"></a>
- [1.1](#classes-naming) Class names, class categorie names and class variable names should be in CamelCase starting with an uppercase character

  ```smalltalk
    "bad"
    ichelloworld
    Icelloworld
    ichelloWorld

    "good"
    ICHelloWorld
 ```

<a name="classes--prefix"></a><a name="1.2"></a>
- [1.2](#classes-prefix) Class names should be prefixed with 'IC'

  ```smalltalk
    "bad"
    HelloWorld
    icHelloWorld
    IcHelloWorld
    IChelloWorld


    "good"
    ICHelloWorld
 ```
**[⬆ back to top](#table-of-contents)**

## Messages
<a name="messages--naming"></a><a name="2.1"></a>
- [2.1](#messages-naming) Message names should be in Camelcase starting with a lowercase character

  ```smalltalk
    "bad"
    sendexampleMessage
    SendExampleMessage
    

    "good"
    sendExampleMessage
 ```

<a name="messages--structure"></a><a name="2.2"></a>
- [2.2](#messages-structure) Messages should be structured in the following form: message declaration, optional comment for describing the purpose of the message, blank line and message body. The message body should be intended with a tab. Note: a simple message like an accessor should not need an comment.

  ```smalltalk
    "bad"
    instanceVariable: anObject
        instanceVariable := anObject
    
    instanceVariable: anObject
    instanceVariable := anObject

    instanceVariable: anObject
    "amazing accessor"
        instanceVariable := anObject


    "good"
    instanceVariable: anObject
    
        instanceVariable := anObject

    instanceVariable: anObject
        "amazing accessor"
    
        instanceVariable := anObject
 ```
<a name="messages--accessors"></a><a name="2.3"></a>
- [2.3](#messages-accessors) Access to instance variables should be always realized through accessors (except accessors themself)

  ```smalltalk
    "bad"
    intialize
    
         instanceVariable := InstanceVariable new. 

    
    "good"
    initalize

        self instanceVariable: InstanceVariable new.    
 ```
**[⬆ back to top](#table-of-contents)**