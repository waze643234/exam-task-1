``` csharp
using System;
using System.IO;

public interface ILogTarget
{
    void Write(string message);
}

public class ConsoleLogTarget : ILogTarget
{
    public void Write(string message)
    {
        Console.WriteLine(message);
    }
}

public class FileLogTarget : ILogTarget
{
    private readonly string _filePath;

    public FileLogTarget(string filePath = "log.txt")
    {
        _filePath = filePath;
    }

    public void Write(string message)
    {
        File.AppendAllText(_filePath, message + Environment.NewLine);
    }
}

public class DatabaseLogTarget : ILogTarget
{
    public void Write(string message)
    {
       
    }
}

public class TelegramLogTarget : ILogTarget
{
    public void Write(string message)
    {
        
    }
}

public class CloudLogTarget : ILogTarget
{
    public void Write(string message)
    {
        
    }
}

public class Logger
{
    public void Log(string message, ILogTarget target)
    {
        if (target == null) throw new ArgumentNullException(nameof(target));
        target.Write(message);
    }
}
