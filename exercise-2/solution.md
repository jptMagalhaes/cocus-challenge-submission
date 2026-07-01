# Exercise 2 - Code Review

## Original Code

```csharp
if (message is MessageA)
{
    var messageA = message as MessageA;
    messageA?.MyCustomMethodOnA();
}
else if (message is MessageB)
{
    var messageB = message as MessageB;
    messageB?.MyCustomMethodOnB();
    messageB?.SomeAdditionalMethodOnB();
}
else if (message is MessageC)
{
    var messageC = message as MessageC;
    messageC?.MyCustomMethodOnC();
}
```

## Quality Assessment

This code works but it is not production quality.

Every branch does the same thing: check the type, cast it, call a method. The intent is simply "handle this message" but that is buried under repetitive, noisy branching that hurts readability.

The structural problem is that this violates the Open/Closed Principle. Every new message type requires opening this code and adding another `else if`. That is a regression risk that compounds over time.

The caller also knows too much. It has direct knowledge of `MyCustomMethodOnA`, `MyCustomMethodOnB`, and so on. That knowledge does not belong here.

## Proposed Solution

Give each message type the responsibility to handle itself by defining a shared interface:

```csharp
public interface IMessage
{
    void Handle();
}

public class MessageA : IMessage
{
    public void Handle() => MyCustomMethodOnA();
}

public class MessageB : IMessage
{
    public void Handle()
    {
        MyCustomMethodOnB();
        SomeAdditionalMethodOnB();
    }
}

public class MessageC : IMessage
{
    public void Handle() => MyCustomMethodOnC();
}
```

The calling code becomes:

```csharp
message.Handle();
```

No type-checking, no casting, no branching. Each class owns its own behaviour and the caller knows nothing about the internals.

## How the Correct Type Is Resolved

The caller needs to receive an `IMessage` from somewhere. A Factory handles that responsibility:

```csharp
public static class MessageFactory
{
    public static IMessage Create(string type) => type switch
    {
        "MessageA" => new MessageA(),
        "MessageB" => new MessageB(),
        "MessageC" => new MessageC(),
        _ => throw new ArgumentException($"Unknown message type: {type}")
    };
}
```

```csharp
IMessage message = MessageFactory.Create(type);
message.Handle();
```

The switch still exists but it lives in one place with one job: object creation. Adding `MessageD` means one new line in the factory and one new class. Nothing else in the codebase changes.

## Summary

| | Original | Proposed |
|---|---|---|
| Readability | Verbose, hard to follow | Clear and direct |
| Adding a new type | Modify existing code, risk regression | Add a new class, touch nothing else |
| Responsibility | Caller knows too much | Each class owns its own behaviour |
