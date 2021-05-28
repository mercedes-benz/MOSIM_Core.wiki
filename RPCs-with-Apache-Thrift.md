## What is Apache Thrift? 

[Apache Thrift](https://thrift.apache.org/) is a software framework for scalable cross-language services development. It enables the communication and exchange of data in a heterogeneous service environment, including the efficient and seamless transfer of information between C#, C++, Python, JavasScript and many other languages. 

### What are Thrift Services and Trift Data Types? 

We can define function interfaces in apache thrift, which are called services. Services are comparable to class definitions. Once instantiated, the methods defined for the class can be called, just as with any other object in the native programming language. Hence, from a developer perspective, I can call any function on the thrift object regardless of whether it is implemented in my own language or in any other language. 

Here is an example of a simple MotionModelUnit with a single DoStep method. Note, that the actual MotionModelUnit provides more functionality. 

```
service MotionModelUnit
{
   MSimulationResult DoStep(1: double time, 2: MSimulationState simulationState)
}
```

In order to communicate complex data types, it is possible to define additional enums and structs in thrift. Services are called using these specific data types. In the example above, MSimulationState and MSimulationResult are such complex data types. Datatypes can contain required and optional fields. For example, to transfer 3 dimensional vectors, we cannot directly utilize Unities vector class, but have to define our own MVector3 data type:

```
struct MVector3
{
   1: required double X;
   2: required double Y;
   3: required double Z;
}
```

In case of the MSimulationState, it does contain optional fields for constraints, scene manipulations and events. These fields can be left empty, if there are for example no constraints defined, yet. The MSimulationState struct contains mostly other complex data types:

```struct MSimulationState
{   
   1: required avatar.MAvatarPostureValues Initial;
   2: required avatar.MAvatarPostureValues Current;
   3: optional list<constraints.MConstraint> Constraints;
   4: optional list<scene.MSceneManipulation> SceneManipulations;
   5: optional list<MSimulationEvent> Events;
}
```

### What are Thrift Definition Files?

Thrift definition files are used to describe service interfaces and datatypes. 
