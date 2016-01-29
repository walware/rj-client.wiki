#### Precondition:
~~~ java
RService r ;
IProgressMonitor monitor ;
~~~


#### Read an Array

If you have a character array in R, RService.evalData returns an RArray with an RCharacterStore. Use the functions of RDataUtil to verify and cast the returned type: 

~~~ java
RObject robj= r.evalData("array(LETTERS, c(10, 10))", monitor);
// check and cast of the RObject
RArray<RCharacterStore> array= RDataUtil.checkRCharArray(robj, 2);
// get values from the data store (RStore)
array.getData().getChar(0); // "A"

// use RDataUtil.getDataIdx to compute the index in the store
int[] dims= new int[] { 10, 10 };
array.getData().getChar(RDataUtil.getDataIdx(dims, 1, 1)); // "L"
~~~

#### Write an Array

In the majority of cases it is recommend to use RObjectFactoryImpl to create new RObjects.

~~~ java
RObjectFactoryImpl factory= RObjectFactoryImpl.INSTANCE;

// create the data store (RStore)
RCharacterStore store= factory.createCharData(100);
// set values
store.setChar(0, "A");
store.setChar(1, "B");
// use RDataUtil.getDataIdx to compute the index the store
int[] dims= new int[] { 10, 10 };
store.setChar(RDataUtil.getDataIdx(dims, 1, 1), "L");

// create the RObject
RArray<RCharacterStore> robj= factory.createArray(store, dims);
// assign the array to a variable in R
r.assignData("X", robj, monitor);
~~~

Alternatively if you already have a java String array:
~~~ java
String[] values= ;
RArray<RCharacterStore> robj= factory.createCharArray(values, new int[] { 10, 10 });
r.assignData("X", robj, monitor);
~~~
