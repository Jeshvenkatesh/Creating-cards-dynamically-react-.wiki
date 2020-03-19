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

# **CSS Modules**
-->Components are modular and independant. Having global styles is the only dependency between different components. CSS module creates a local scope for the css classes. It makes our components completely independent and saves our app from all the troubles of global classes.
It creates unique class name for all the classes that we write using file name, class name and hash value. 
create css module file: filename.module.css