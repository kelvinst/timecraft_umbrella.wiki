Task manager tools are basically the place where we save the tasks to.

Here is a list of the task managers we plan to support:

- Apple Reminders
- Microsoft To-Do's
- Things
- [Todoist](./todoist-(task-manager))

The idea on timecraft is that we are only a midway integrator for the tools, so we do not persist any task information besides the id. Instead, we delegate this responsibility to the task manager, and only save the link between the task and its origin.

So when you import tasks from a given source to the task manager, we create the task on the task manager and save a link between them, so we can know the source. If possible, the link is going to somewhere on the task manager too, but we save it locally, as sometimes that is a bit tricky as there is no specific place for it.