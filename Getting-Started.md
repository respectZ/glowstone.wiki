## Installation
`go get github.com/respectZ/glowstone`

## A brief example
```go
  package main

  import (
    "path/filepath"
    "github.com/respectZ/glowstone"
  )

  func main() {
    // Create a project environment.
    project := glowstone.NewProjectV2()

    // Set your RP and BP path.
    // Below is the default value.
    project.BP.Path = filepath.Join("packs", "BP")
    project.RP.Path = filepath.Join("packs", "RP")

    // Preload BP and RP packs from the path.
    // Warning: this may causes some error for some compabilities.
    // This isn't necessary if you didn't need read.
    // Alternative option is by reading the required files only.
    project.Preload()

    // Do something here.

    project.Save()
  }
```