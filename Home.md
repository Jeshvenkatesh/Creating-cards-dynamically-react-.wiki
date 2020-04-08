# **Module export and import:**
ES6 enables developers to write modular code. Basically, we can split reusable code into separate files. 
   -->Export makes a module accessible in other files. Modules can be exported in two ways==> default and named export.
 -->Import is used to add different modules in a Javascript file.It has different syntax based on the export method used by the target module.
# **Props:**
Props is used to pass data to the components. It is an object with some key-value pairs to hold passed data. It is a read-only object which means the data coming from the parent component should not be changed by the child component.
To send props into a component, use the same syntax as HTML attributes. These attributes wraps into an object. 
In case of function based component, object passed as an argument.
To access: props.keyname
In case of class based component. It adds as an property. To access: this.props.keyname

# **State**
The main purpose of state is UI render based on some data and later we can change the data. The state is similar to the props, but it is private and fully controlled by the component. It is an object and it can hold any type of value (like number, string,boolean,array or object) that belongs to the component.
this.state={}
Refer to the state object anywhere in the component by using this.state.propertyName.
To update a value in the state object by using this.setState() method. When a value in the state object changes, the component will re-render, UI is updated according to the new values.

# **CSS Modules**
-->Components are modular and independant. Having global styles is the only dependency between different components. CSS module creates a local scope for the css classes. It makes our components completely independent and saves our app from all the troubles of global classes.
It creates unique class name for all the classes that we write using file name, class name and hash value. 
create css module file: filename.module.css

# **==>Note:** 
Whenever setstate() method is called you pass some data to it. using this data it updates the state object. Once the state object is updated it calls render() method and whatever the code inside the render method is executed again using the updated state value so UI is updated with new state object.

# **Creation cycle:**
-->Inside the constructor, use props to set default state. (Behind the scenes it is called)
Eg: this.state={
               count:this.props.minCount
              }
-->render() is called. Whenever render() method is called, whatever the JSX code is written that is mounted in the browser Dom and that is visible.
--> render child components
-->Final lifecycle callback function is called ComponentDidMount(): It tells that successfully component is mounted. 

# **Updating Cycle:**
It is executed whenever you called the setState() method.
-->shouldComponentUpdate(nextProps, nextState): it decide whether to update or not ? It returns true: means the component needs to update.
Eg: shouldComponentUpdate(nextProps, nextState){
     if(nextState.count>= this.props.mincount && nextState.count<= this.props.maxcount){
             return true;
          }
             return false;
     }
(whatever the values passed in the setState() method is access in the shouldComponentUpdate()).
-->render()
-->render childcomponent()
-->componentDidUpdate()

# **Promises**
A promise is used to handle the asynchronous results of an operation. It defers the execution of the code block until an asynchronous request is completed. This way other operations keep running without interruption.

A promise has three states:
a)Pending: This means the operation is going out.
b)Fulfilled : This means the operation is completed.
c)Rejected : The operation did not complete and an error can be thrown.

then() method is called when the resolve() is executed. It receives data passed in the resolve() method as argument.
catch() method is called when the reject() is executed. It  receives data passed in the reject() method as argument.

# **OOP**
In OOP we combine the variables and related functions into a unit. This unit is called an Object. The variables are called object properties and functions are called as object methods. Building applications with objects allows us to adopt some valuable techniques: Inheritance, Polymorphism and Encapsulation. With inheritance and encapsulation—to easily reuse code and abstract functionalities into specialized objects.
**Inheritance** refers to an object being able to inherit methods and properties from a parent object.
**Encapsulation **refers to enclosing all the functionalities of an object within that object so that the object’s internal workings (its methods and properties) are hidden from the rest of the application. This allows us to localize specific set of functionalities on objects.
Classes are blueprints for creating objects. To create a new class we use the "class" keyword. A class consists of properties and methods. Javascript classes also supports Inheritance. To inherit the properties and methods of another class, the **extends **keyword is used.
Object-Oriented Programming in JS is about two things: 1) Creating individual objects from a common object. 2) Inheritance

# **Object:**
An object is an unordered list of primitive data types (and sometimes reference data types) that is stored as a series of name-value pairs. Each item in the list is called a property (functions are called methods). Property names can be a string or a number, but if the property name is a number, it has to be accessed with the bracket notation.
 var ageGroup = {30: "Children", 100:"Very Old"};
console.log(ageGroup["30"]); // Children
One of the main differences between** reference data type and primitive data types** is reference data type’s value is stored as a reference, it is not stored directly on the variable, as a value.

var person = {name: "Kobe"};
var anotherPerson = person;
person.name = "Bryant";
console.log(anotherPerson.name); // Bryant
console.log(person.name); // Bryant
These are the two common ways to create objects: 
1)Object Literals:
var mango = {
color: "yellow",
shape: "round",
sweetness: 8,

howSweetAmI: function () {
console.log("Hmm Hmm Good");
}
}
2)Object Constructor:

 A constructor is a function used for initializing new objects, and you use the new keyword to call the constructor.
The two primary ways of accessing properties of an object are with dot notation and bracket notation. 
## **Own and Inherited Properties**
To find out if a property exists on an object (either as an inherited or an own property), you use the in operator
eg: var school = {schoolName:"MIT"};
console.log("schoolName" in school);  // true
To find out if an object has a specific property as one of its own property, you use the **hasOwnProperty** method.
var school = {schoolName:"MIT"};
console.log(school.hasOwnProperty ("schoolName"));  // true
## **Accessing and Enumerating Properties on Objects**
// Create a new school object with 3 own properties: schoolName, schoolAccredited, and schoolLocation.
var school = {schoolName:"MIT", schoolAccredited: true, schoolLocation:"Massachusetts"};

//Use of the for/in loop to access the properties in the school object
for (var eachItem in school) {
console.log(eachItem); // Prints schoolName, schoolAccredited, schoolLocation

}
## **Serialize and Deserialize Objects**
To transfer your objects via HTTP, you will need to serialize it (convert it to a string); you can use the JSON.stringify function to serialize your objects.  so we cannot access the properties with dot notation (like christmasListStr.mike). To Deserialize your object (convert it to an object from a string), you use the JSON.parse function.

// To print a stringified object with formatting, add "null" and "4" as parameters:
JSON.stringify (christmasList, null, 4);
// "{
    "mike": "Book",
    "jason": "sweater",
    "chels": "iPad"
}"
var christmasListStr = '{"mike":"Book","jason":"sweater","chels":"iPad"}';
// Let’s convert it to an object
var christmasListObj = JSON.parse (christmasListStr)




