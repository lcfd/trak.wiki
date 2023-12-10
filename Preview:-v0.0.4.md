## New concept: `work`

Sometimes saying that we are doing a project it's not enough.
Many times a project is split into many activities and budgets.
The tasks my have different deadlines and costs.

For example, you have sold 16 hours of work to a customer at 50€/h.

Another—deeper—example. 

You are building a complex service.
You cover many positions in the development of the service.
The budget of the customer is split differently in the various phases and kinds of tasks.
So a `work` can be: `Backend January`, `Frontend fixes` or `Analysis 2`.

So, a `work` is how you track commissions and works inside a project.

You are now able to use the command:

`trak create work <optional_nome-progetto> --hours 16 --from 2023-04-20 --to 2023-05-20 --fare 50`.

`--from`, `--to`, `--hours` are mandatory.

Note: The hours will be converted into minutes.

A `work` will be stored like this:

```
[
 {
  "project": "project_id",
  "time": number, // in minutes  
  "fare": number,
  "from": date,
  "to": date  
 }
]
```

## New command: `create` (2/3 DONE)

This is the entry point to create data:

- session | DONE |
- project | DONE | (Note: removed from `projects`.)
- work | After work feature | (more details in the dedicated section and in the projects section)

### Did you forget to start your timer? 

Now you can create a session with one command.
Example: `trak create session <nome-progetto> --from 09:00 --hours 3 --minutes 20` 

If you omit the project's name, the project list will be displayed.

---

DONE ↓

---

## `projects`

### Use only configured projects

From now on you can only use configured projects with the CLI commands, apart from `projects list` and `report ...`. 

If during the `start` command you use a project that does not exist in the `projects`, an error will be shown.
The intention is to avoid the creation of duplicates and confusion.

### Remove create command

Since the addition of `create` group of commands the `create` command in `projects` doesn't make sense anymore.

### Dedicated folders to projects

Projects until v0.0.3 were stored in `config.json`.
Every project now has a dedicated folder.

The folder should contain:
- The `details.json` file that contains the info that before was in `config.json`
- The `works.json` file that contains the active works
- The `archived_works.json` that contains the closed/finished works 

## `report`

### Usability

Removed the need for `single` command, now you can use `trak report <name-of-project>`. 
`trak report` will show all the projects, you can omit `all`.

The `<name-of-project>` `all` is now reserved, and is an alias for `trak report`

### Readability

Add Total time as the last row to the main table if listing all projects
Use only tables, instead of boxes, to reduce the clutter

### details

Add the `-d` `--details` flag to show all the done sessions.
The project's details table won't be shown if there aren't session records

Fix: if missing `end` property, now it shows `🏃 Ongoing` and doesn't trigger errors