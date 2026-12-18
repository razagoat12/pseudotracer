# 9618 Computer Science

Free interactive study tools for Cambridge International AS and A Level Computer Science (9618). Everything runs in the browser: there is nothing to install, no sign-up, and nothing is downloaded or sent anywhere.

## Tools

| Tab | File | What it does |
|---|---|---|
| Home | `home.html` | Start page with a live trace-table demo and a card for each tool |
| Pseudocode tracer | `tracer.html` | Runs 9618 pseudocode one line at a time and shows every variable, array, record and output as you step forwards and back. 34 example programs, or write your own |
| Stacks and queues | `stacks.html` | Push, pop, enqueue and dequeue with top, front and rear pointers, in pseudocode and Python |
| CPU and F-E cycle | `cpu.html` | Registers, buses and the fetch-execute cycle in register transfer notation, plus interrupts |
| ADT exam practice | `adt.html` | Stacks, queues and linked lists marked the way Paper 2 mark schemes award marks: generated diagram drills, explain questions with a mark-point checklist, complete-the-steps algorithms and quick facts |
| Logic gates | `gates.html` | Build circuits from AND, OR, NOT, NAND, NOR and XOR gates, flip the inputs and watch the outputs; live Boolean expression and truth table, build-from-expression and a practice mode |
| Arrays and sorting | `arrays.html` | A method for array questions, common patterns, and a bubble sort lab with classic bugs to switch on |
| Array questions | `arrayq.html` | The eight shapes Paper 2 array questions take, each with a method, a practice question, a model answer and a mark checklist |
| Rapid revision | `revise.html` | Trace tables, assembly, bit shifts and masks, logic gates, structure charts, functions, linked lists and the development life cycle |

`index.html` is the shell: a tab bar that loads each tool in its own frame. Tabs can be linked directly, for example `index.html#tracer` or `index.html#gates`.

## The pseudocode tracer

The tracer has its own interpreter for 9618 pseudocode, written in JavaScript, so it starts instantly and works offline. It supports `DECLARE` (including 1D and 2D arrays with any bounds), `CONSTANT`, `INPUT`/`OUTPUT`, `IF`, `CASE`, `FOR`/`STEP`, `WHILE`, `REPEAT`, procedures and functions with `BYVAL`/`BYREF`, `TYPE … ENDTYPE` records, text files, and the 9618 string and number functions. It checks types the way an examiner would (for example, a REAL cannot be stored in an INTEGER) and explains every error in plain words.

## Running it

Open `index.html` in a browser, or serve the folder with any static web server:

```
python -m http.server 8000
```

then visit `http://localhost:8000`. To publish it, enable GitHub Pages for this repository (Settings → Pages → Deploy from branch → `main`, root folder).

Progress such as written answers and practice scores is kept in the browser's local storage on each device.

## Note

An independent study site. It is not produced or endorsed by Cambridge University Press & Assessment. Practice questions are original and written in the style of the exam; no past-paper questions or mark schemes are reproduced.
