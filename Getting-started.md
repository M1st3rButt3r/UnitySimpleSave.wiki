## Instalation
To install SimpleSave you have to open the package manager (window>packagemanager). There have to click + and then "Add from git URL". Lastly you have to paste this link https://github.com/M1st3rButt3r/UnitySimpleSave.git and click add. Now you can use SimpleSave!
## Basic saving and loading
You can set and get any serializable type like this:
```csharp
...
void Start() 
{
    SimpleSave.Set("number", 1); // Sets the variable with the key "number" to one
    int number = SimpleSave.Get<int>("number"); // Gets the variable with the key "number" and casts it to the type int
}
...
```
Important this example stores the data just for the session and if you close the application it's lost. To save the data to the disk you have to call `SimpleSave.Save("firstsave.save")` like this:
```csharp
...
void Start() 
{
    SimpleSave.Set("number", 1); // Sets the variable with the key "number" to one
    SimpleSave.Save("firstsave.save"); // Saves all data which is currently set to the file "firstsave.save"
}
...
```
To load this data again you have to call `SimpleSave.Load("firstsave.save")` like this:
```csharp
...
void Start() 
{
    SimpleSave.Load("firstsave.save"); // Loads from "firstsave.save" into the buffer
    int number = SimpleSave.Get<int>("number"); // Gets the variable with the key "number" and casts it to the type int
}
...
```