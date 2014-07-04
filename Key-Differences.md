CocosSharp is a new version of the venerable Cocos2D framework.   It arrived to C# through a road that started with Objective-C (Cocos2D), then to C++ (Cocos2D-x), then to C# (Cocos2D-XNA).  

While we set out to build CocosSharp, we wanted to create an idiomatic version of Cocos2D for the .NET environment.   So we took Cocos2D-XNA, and we changed it in various ways.  This document describes the changes

# Actions as Immutable Recipes

Some of the code that we had inherited from Cocos2D was a model where Actions were objects that described changes to nodes on a scene.   These objects were instantiated and would both be a recipe as well as being the state keepers of the action as it progressed.

A common idiom was to create a blueprint for the action that you desired, and in many cases, copies of this blueprint would be made.  For example, move from point a to b, and then create a reverse action based on moving from point b to a.   Another common idiom was to create an action for an object, then make a copy and attach the result to another object as well (for example, to have two objects track each other).

This resulted in cumbersome code, as there would be invocations to an interface method to clone an object, then typecasting would be involved, throwing away the safety of the .NET type system.

Internally, things were a lot worse.  The copying idioms that had been accumulated over the years had give birth to two different implementation patterns, which were the source of difficult to diagnose bugs: sometimes a copy would create a new object, and sometimes it would populate an existing copy with the state from the object.

The code was messy, hard to debug, and hard to follow.

We opted for a simpler design.   In CocosSharp, Actions are immutable recipes that describe an intent.  They might describe the movement from point A to point B, but would never maintain the state of the object while it is moving from those two points.   Instead, we made it so that Action objects create ActionState objects upon the action being initiated.   These ActionState objects are transient, created on demand, and they are the only ones that track the state of the nodes that they affect.   Actions themselves are immutable objects, and can easily be shared, and the entire notion of copying has been eliminated.

# .NET Idioms

The original codebase had accumulated