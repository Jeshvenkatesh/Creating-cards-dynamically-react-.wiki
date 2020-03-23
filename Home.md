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