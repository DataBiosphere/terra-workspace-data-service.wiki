This page shows how various TSVs are interpreted, specifically focusing on handling of smart quotes.

---

```
sys_name	mycolumn
11111111	"hello"
```
Creates a value in `mycolumn`:
* **WDS with smart-quote replacement:** scalar `hello`
* **WDS without smart-quote replacement:** scalar `hello`
* **Entity Service**: scalar `hello`

---

```
sys_name	mycolumn
11111111	“hello“
```
creates the following value in the column `mycolumn`:
* **WDS with smart-quote replacement:** scalar `“hello“`
* **WDS without smart-quote replacement:** scalar `“hello“`
* **Entity Service:** scalar `“hello“`

---

```
sys_name	mycolumn
11111111	I said “hello“ first
```
creates the following value in the column `mycolumn`:
* **WDS with smart-quote replacement:** scalar `I said “hello“ first`
* **WDS without smart-quote replacement:** scalar `I said “hello“ first`
* **Entity Service:** scalar `I said “hello“ first`

---

```
sys_name	mycolumn
11111111	["hello","world"]
```
creates the following array values in the column `mycolumn`:
* **WDS with smart-quote replacement:** array `hello`, `world`
* **WDS without smart-quote replacement:** array `hello`, `world`
* **Entity Service:** array `hello`, `world`

---

```
sys_name	mycolumn
11111111	[“hello“, “world“]
```
creates the following array values in the column `mycolumn`:
* **WDS with smart-quote replacement:** array `hello`, `world`
* **WDS without smart-quote replacement:** scalar `[“hello“, “world“]`
* **Entity Service:** scalar `[“hello“, “world“]`

---

```
sys_name	mycolumn
11111111	["I said “hello“", "You said “world“"]
```
creates the following values in the column `mycolumn`:
* **WDS with smart-quote replacement:** scalar `[\"I said “hello“\", \"You said “world“\"]`
* **WDS without smart-quote replacement:** array `I said “hello“`, `You said “world“`
* **Entity Service:** array `I said “hello“`, `You said “world“`



