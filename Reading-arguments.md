The native `SerializedArgumentParser`s and `SwitchArgumentParser`s provide you with help strings along with the usage and syntax.

An example argument string looks like this: `<argument1:String> [argument2:User]`

`[argument]` - optional argument, with the default value set  
`<argument>` - required argument, the default value is not set  
`argumentName...` - a catch-all argument, all the arguments after this argument are combined into a single large string  
`argumentName...*` - a rest argument, all the arguments after this argument are resolved to this type  
