# Multithreading

A small C# console app that shows how threads run side by side and share a resource safely.

It starts three threads. Each one reports its start, five steps and its end, one second apart. A `lock` keeps their
messages from mixing on the console, and `Thread.Join` makes the program wait for all of them.

## Concepts

- Creating and starting threads with `Thread`
- Protecting a shared resource with `lock`
- Waiting for threads to finish with `Join`

## Running

You need the [.NET 8 SDK](https://dotnet.microsoft.com/download).

```bash
dotnet run --project ThreadManager
```
