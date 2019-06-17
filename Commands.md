# Commands

The command pattern is inspired by CQRS, one of the Microsoft's patterns for designing Domain logic.
We adopt a concept of "Commands" for the API, which makes the API decoupled from the rest of the system,
meaning that EntityFramework is actually a soft dependency. 

Using this pattern we can swap interfaces one by one, without even changing business logic in the API and Web project because they rely only on Interfaces.

A command looks like this:
```c#
public interface IExampleCommand : ICommand<ExampleRequestDTO, ExampleResponseDTO> {}
```
This means that the command takes a DTO in form of a requests and gives a DTO response. It's very important we use our own DTO logic instead of EF, because that way we are completely decoupled from the underlying library for handling execution of such commands.

Later, we decide on which library will handle the command. In case of this project ( for now ), we use Entity Framework as the implementation. So we make a class that'll implement this command in context of a Entity Framework.

Once we do that, we just need to let the *.NET API Core project*, using the builder:
```c#
builder.AddTransient<IExampleCommand, EFExampleCommand>();
```

Now in the application we just reference the interface and voila! we have been freed of tight coupling of the applications.