# Commands

The command pattern is inspired by CQRS, one of the Microsoft's patterns for designing Domain logic.
We adopt a concept of "Commands" for the API, which makes the API decoupled from the rest of the system,
meaning that EntityFramework is actually a soft dependency. 

Using this pattern we can swap interfaces one by one, without even changing business logic in the API and Web project because they rely only on Interfaces.

A command looks like this:
```c#
public interface IExampleCommand : ICommand<ExampleRequestDTO, ExampleResponseDTO> {
    /* Implementation */
}
```
This means that the command takes a DTO in form of a requests and gives a DTO response. It's very important we use our own DTO logic instead of EF, because that way we are completely decoupled from the underlying library for handling execution of such commands.
