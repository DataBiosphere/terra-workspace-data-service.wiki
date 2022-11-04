This TSV:
```
sys_name	mycolumn
11111111	"hello"
```
creates the following value in the column `mycolumn`:
* WDS with smart-quote replacement: `hello`

---
This TSV:
```
sys_name	mycolumn
11111111	“hello“
```
creates the following value in the column `mycolumn`:
* WDS with smart-quote replacement: `“hello“`

---
This TSV:
```
sys_name	mycolumn
11111111	I said “hello“ first
```
creates the following value in the column `mycolumn`:
* WDS with smart-quote replacement: `I said “hello“ first`

---
This TSV:
```
sys_name	mycolumn
11111111	["hello","world"]
```
creates the following array values in the column `mycolumn`:
* WDS with smart-quote replacement: `hello`, `world`

---
This TSV:
```
sys_name	mycolumn
11111111	[“hello“, “world“]
```
creates the following array values in the column `mycolumn`:
* WDS with smart-quote replacement: `hello`, `world`

---
This TSV:
```
sys_name	mycolumn
11111111	["I said “hello“", "You said “world“"]
```
creates the following values in the column `mycolumn`:
* WDS with smart-quote replacement: string scalar: `[\"I said “hello“\", \"You said “world“\"]`




