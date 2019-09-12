UnMarshaling JSON with multiple keys

```golang
package main

import (
	"encoding/json"
	"fmt"
)

func main() {
	type subLevel map[int16]float64
	// type topLevel map[string]subLevel

	// either way works
	var finalObject map[string]subLevel
	//finalObject := topLevel{}

	json_test := []byte(`{"hello":{"0":29839,"1":99876},
	"mac":{"0":25456,"1":87689}}`)
	if err := json.Unmarshal(json_test, &finalObject); err != nil {
		fmt.Println(err)
	}

	fmt.Println("Final Object : ", finalObject)
}
```

[GO Lang play](https://play.golang.org/p/giQVTg1edFf)