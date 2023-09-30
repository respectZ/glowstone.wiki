## Installation
`go get github.com/respectZ/glowstone`

## A brief example
```go
package main

import (
	glowstone "github.com/respectZ/glowstone"
)

func main() {
	// Create a new `env` like project
	project := glowstone.NewProject()

	// Set your working directory. Below is the default value.
	project.SetBPDir("./packs/BP/")
	project.SetRPDir("./packs/RP/")

	// Loads en_US.lang, etc.
	project.Initialize()

	// Do your stuff here

	// Don't forget to save!
	project.Save()
}

```