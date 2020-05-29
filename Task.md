### 1. General Task
> Evented interface 

### 2.How to use

```D
import hunt.framework.task.TaskExecutor;

class TaskDemo : TaskExecutor 
{
    void execute()
    {
        writeln("hello world");
    }
}

TaskDemo taskDemo = new TaskDemo();
taskDemo.execute();
``` 