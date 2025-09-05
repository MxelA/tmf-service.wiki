### Structure

```
├── cmd
│   ├── app.go
├── internal
│   ├── app
│   ├── core
│   ├── migs
│   ├── mws
│   ├── pkg
│   ├── schm
├── main.go
```

Based on structure above, there’s couple of directories live at `internal`. Starting from `app` directory, which use to handle the application initialization and the only package that would be called by `cmd` package at project root. The `core` directory contain all packages that required by the application and tend to be global, meaning those packages could be injected to the package that lived at `pkg` directory. `migs` directory contain database migration files, `mws` is directory where application middleware lived. `schm` is request and response schema. Finally the `pkg` directory where all packages a.k.a modules lives.

### Package
Package that lives at `pkg` directory enforce to only contain business logic and data access layer by default. These to make sure all package have same responsibility and prevent irregularity.

```
pkg
└── mymod
  ├── handler.go
    ├── model.go
    ├── repository.go
    ├── router.go
    ├── service.go
    └── mymod.go
```

A package should contain these 6 files that represent each functionality.
- `model.go` contains database model, those model should be private and couldn’t be access by other package.
- `repository.go`, this is where data access layer should be define.
- `service.go` contain the business logic.
- `handler.go` filled up with method to handle request.
- `router.go` is place to define and serve the routes for module.
- Main file to construct the package and initiate the functionality from each files, starting from `repository`, `service`, `handler` then `router`.

### Communication
Now talk about the elephant in the room, communication. Even though module are independent, there are some cases where it need to talk to other module (e.g notify placed order) and its hard to deal without calling other module’s method directly since the code is lived under same roof. Those action result in changing the pattern of the module from loosely to tightly coupled, this of course breaking the rules of modularity. To prevent those action we could implement the [Event Driven](https://github.com/mehdihadeli/awesome-software-architecture/blob/8df633cf864ee3df6d4b73dab69b840d58276d89/docs/event-driven-architecture.md) concept using Publish/Subscribe model which communicate in Asynchronous way, which keep our module loosely couple and independent.

### Internal
Let’s take look the structure details but we’re going to focus to `internal` directory specifically the `app`, `core` and `pkg`

![package_management](https://github.com/user-attachments/assets/928157f1-1577-4cea-874e-026883f690a8)

The heart of this structure is live at the internal directory. Notice the image above where core and packages from pkg was initialized at app package marked by direct point by purple arrow, the purpose of this was to made the injection of dependencies to each packages at pkg easier, meaning dependencies from core could be injected directly as marked by grey arrow. We would look the implementation next.

This directory is introduced by Go 1.19, packages lived at this directory became private and couldn’t be imported by other project, this behavior was enforced by compiler. Below here is some of main directories that we need to look to understand how each component interact with each other.