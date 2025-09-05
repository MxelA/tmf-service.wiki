## Structure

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

Let’s take look the structure details but we’re going to focus to internal directory specifically the app, core and pkg

![package_management](https://github.com/user-attachments/assets/928157f1-1577-4cea-874e-026883f690a8)

The heart of this structure is live at the internal directory. Notice the image above where core and packages from pkg was initialized at app package marked by direct point by purple arrow, the purpose of this was to made the injection of dependencies to each packages at pkg easier, meaning dependencies from core could be injected directly as marked by grey arrow. We would look the implementation next.

This directory is introduced by Go 1.19, packages lived at this directory became private and couldn’t be imported by other project, this behavior was enforced by compiler. Below here is some of main directories that we need to look to understand how each component interact with each other.