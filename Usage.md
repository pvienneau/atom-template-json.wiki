# Usage

In order to generate a full `JSON` object from a template, create yourself a `.template.json`. A below example code is shown below. When you want to generate a `JSON` file, run <kbd>cmd</kbd>+<kbd>shift</kbd>+<kbd>p</kbd>. The generated JSON will be outputted to a `.json` file with the same filename.

```
[
   {{repeat(15)}}
   {
      id: {{id()}},
      name: {{string(15)}},
      description: {{string(100)}},
      date_created: {{rand_datetime()}}
   }
]
```

## Commands

### repeat(count)

#### Description
Repeats the next element the number of times specified by **count**.

#### Parameters
**count [int]**: Number of times to repeat the next element. Defaults to 1.

#### Usage
```
[
   {{repeat(2)}}
   {
      "text": "repeat this twice."
   }
]
```
Generated JSON:
```
[
   {
      "text": "repeat this twice."
   },
   {
      "text": "repeat this twice."
   }
]
```

***

### string(length)

#### Description
Generate a *lorem ipsum* string of defined **length**.

#### Parameters
**length [int]**: Length of string. Defaults to 25.
***
### random(min, max)

#### Description
Generate a random integer, between **min** and **max**.

#### Parameters
**min [int]**: Minimum value for random number. Defaults to 0.
**max [int]**: Maximum value for random number. Defaults to 100.
***
### timestamp()

#### Description
Random timestamp value between `now()` and a week ago.
***
### guid()

#### Description
Generate a integer that is unique to the whole JSON object.
***
### id()

#### Description
Generate a integer that is unique to a [repeated](#repeat) object.

***

### email()

#### Description
Generate a random email.

***

### boolean()

#### Description
Generate a boolean value.

***

### name()

#### Description
Generate a random name. Returns a `first name` & `surname` combination.