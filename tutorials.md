# Tutorials

## setup
first u need to locate the python module "Automata_lib" and change to directory containing it, or u can just update your PYTHONPATH in .bashrc
```bash
#~/.bashrc 
export PYTHONPATH="/path/to/directory:$PYTHONPATH"
```
In future the automata library would be separated and placed in pypi repository (would be installed like normal package with "pip install Restarting-automata")

## How to create automaton in command line by functions
```python
# accept language { a^n b^n c | n >= 0 } union { a^n b^2n d | n >= 0}

from Automata_lib import Automaton
a = Automaton()

a.starting_position = 0
a.size_of_window = 3
a.starting_state = "q0"
a.add_to_alphabet("#", "$", "a", "b", "c", "d")

a.add_accepting_state("Accept")

for i in ["aaa", "aab", "abb", "abc", "bbb", "bbc", "bbd"]:
    a.add_instr("q0", i, "q0", "MVR")

a.add_instr("q0", "#c$", "Accept", "Accept")
a.add_instr("q0", "#d$", "Accept", "Accept")

a.add_instr("q0", "#ab", "q0", "MVR")
a.add_instr("q0", "#aa", "q0", "MVR")
a.add_instr("q0", "bc$", "qc", "MVL")
a.add_instr("q0", "bd$", "qd", "MVL")

a.add_instr("qr", "*", "q0", "Restart")

a.add_instr("qc", "abc", "qr", "['c']")
a.add_instr("qc", "bbc", "qc", "MVL")
a.add_instr("qc", "bbb", "qc", "MVL")
a.add_instr("qc", "abb", "qr", "['b']")
a.add_instr("qd", "bbd", "qd", "MVL")
a.add_instr("qd", "bbb", "qd", "MVL")
a.add_instr("qd", "abb", "qr", "[]")
```

## Creating the same Automata from json

### **`example0.json`**
```json
{
  "starting_state": "q0",
  "starting_position": "0",
  "alphabet": ["#", "$", "a", "b", "c", "d"],
  "accepting_states": ["Accept"],
  "size_of_window": 3,
  "name": "Clear automaton",
  "type": "None",
  "doc_string": "This is clear automaton",
  "instructions": {
    "q0": {
      "['a', 'a', 'a']": [["q0", "MVR"]],
      "['a', 'a', 'b']": [["q0", "MVR"]],
      "['a', 'b', 'b']": [["q0", "MVR"]],
      "['a', 'b', 'c']": [["q0", "MVR"]],
      "['b', 'b', 'b']": [["q0", "MVR"]],
      "['b', 'b', 'c']": [["q0", "MVR"]],
      "['b', 'b', 'd']": [["q0", "MVR"]],
      "['#', 'c', '$']": [["Accept", "Accept"]],
      "['#', 'd', '$']": [["Accept", "Accept"]],
      "['#', 'a', 'b']": [["q0", "MVR"]],
      "['#', 'a', 'a']": [["q0", "MVR"]],
      "['b', 'c', '$']": [["qc", "MVL"]],
      "['b', 'd', '$']": [["qd", "MVL"]]
    },
    "qr": { "['*']": [["q0", "Restart"]] },
    "qc": {
      "['a', 'b', 'c']": [["qr", "['c']"]],
      "['b', 'b', 'c']": [["qc", "MVL"]],
      "['b', 'b', 'b']": [["qc", "MVL"]],
      "['a', 'b', 'b']": [["qr", "['b']"]]
    },
    "qd": {
      "['b', 'b', 'd']": [["qd", "MVL"]],
      "['b', 'b', 'b']": [["qd", "MVL"]],
      "['a', 'b', 'b']": [["qr", "[]"]]
    }
  }
}
```

and then in python
```python
a = Automaton(file="example0.json")
```

## with text file

### **`example0.txt`**
```
starting_state: q0
starting_position: 0
alphabet: #, $, a, b, c, d
accepting_states: Accept
size_of_window: 3
name: Clear automaton
type: None
doc_string: This is clear automaton
q0 aaa -> q0 MVR
q0 aab -> q0 MVR
q0 abb -> q0 MVR
q0 abc -> q0 MVR
q0 bbb -> q0 MVR
q0 bbc -> q0 MVR
q0 bbd -> q0 MVR
q0 #c$ -> Accept Accept
q0 #d$ -> Accept Accept
q0 #ab -> q0 MVR
q0 #aa -> q0 MVR
q0 bc$ -> qc MVL
q0 bd$ -> qd MVL
qr * -> q0 Restart
qc abc -> qr ['c']
qc bbc -> qc MVL
qc bbb -> qc MVL
qc abb -> qr ['b']
qd bbd -> qd MVL
qd bbb -> qd MVL
qd abb -> qr []
```

and then in python
```python
from Automata_lib import Text_Automaton
a = Text_Automaton()
a.load_text("example0.txt")
# or from string splitted to separated lines
a.load_from_string("starting_state: q0\nstarting_position: 0 ...".split("\n))
```

## Testing tapes

for testing if automaton accepts given tape/word use function `iterate_tape(tape: str) -> bool`  

```python
print(a.iterate_tape("#aaabbbc$"))  # True
print(a.iterate_tape("#aaabbbbbbd$"))  # True
print(a.iterate_tape("#aaabbbbb$"))  # False
```

More info you get if u set `a.log_level` to 0, 1 or 2 which corresponds with: Only result, tape after each restart/cycle, tape after each instruction

### example of output (syntax may be changed) for "#aaabbbc$"

#### instructions

<pre>
['#', 'a', 'a', 'a', 'b', 'b', 'b', 'c', '$']
remaining tuples = []
number of copies of text = 4
<b>#, a, a</b>, a, b, b, b, c, $
#, <b>a, a, a</b>, b, b, b, c, $
#, a, <b>a, a, b</b>, b, b, c, $
#, a, a, <b>a, b, b</b>, b, c, $
#, a, a, a, <b>b, b, b</b>, c, $
#, a, a, a, b, <b>b, b, c</b>, $
#, a, a, a, b, b, <b>b, c, $</b>
#, a, a, a, b, <b>b, b, c</b>, $
#, a, a, a, <b>b, b, b</b>, c, $
#, a, a, <b>a, b, b</b>, b, c, $
#, a, a, <b>b, b, c</b>, $
<b>#, a, a</b>, b, b, c, $
#, <b>a, a, b</b>, b, c, $
#, a, <b>a, b, b</b>, c, $
#, a, a, <b>b, b, c</b>, $
#, a, a, b, <b>b, c, $</b>
#, a, a, <b>b, b, c</b>, $
#, a, <b>a, b, b</b>, c, $
#, a, <b>b, c, $</b>
<b>#, a, b</b>, c, $
#, <b>a, b, c</b>, $
#, a, <b>b, c, $</b>
#, <b>a, b, c</b>, $
#, <b>c, $</b>
<b>#, c, $</b>
<b>#, c, $</b>
True
</pre>

#### cycle
<pre>
['#', 'a', 'a', 'a', 'b', 'b', 'b', 'c', '$']
remaining tuples = []
number of copies of text = 4
<b>#, a, a</b>, b, b, c, $
<b>#, a, b</b>, c, $
<b>#, c, $</b>
True
</pre>

#### result
`True`