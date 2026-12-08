# SadServers – The Command Line Murders Investigation

## Objective

Investigate a murder using Linux command-line tools. The challenge provides crime-scene reports, membership records, people records, street records and witness information.

The goal is to use the available clues to identify the murderer.

## 1. Understand the challenge structure

We started by checking our working directory:

```bash
pwd
ls
```

We found the `clmystery` directory containing:

- `instructions`
- `hint1`, `hint2`, `hint3` all the way to `hint8`
- `mystery`
- `cheatsheet.md`

We read the instructions:

```bash
cat clmystery/instructions
```

**Why this command?**

With `cat` we can displays the contents of  `clmystery/instructions`. We needed to understand the challenge rules and the available evidence before starting the investigation.

## 2. Investigate the crime scene

The instructions identified `crimescene` as our starting point.

We checked its contents:

```bash
head clmystery/mystery/crimescene
```

`head` displays the first 10 lines by default. This was useful for inspecting a large file without printing everything. Ok i first `cat`and let me tell you... my terminal bled.

However, the first lines did not contain the useful clues.

We searched for the word `CLUE` because in the instructions we were told that the POLICE labled the file well with important things getting the word `CLUE`:

```bash
grep -in clue clmystery/mystery/crimescene
```

**Breakdown:**

- `grep` searches for matching text.
- `-i` makes the search case-insensitive.
- `-n` displays the line number.
- `clue` is the search pattern.

We discovered three important clues:

1. ATM footage suggested the perpetrator was a tall male, at least 6 feet tall.
2. A wallet believed to belong to the murderer contained membership cards for Rotary Club, Delta SkyMiles, Terminal City Library and Museum of Bash History.
3. A coffee shop witness reported seeing a woman named Annabel leaving before the shots. She had blond spiky hair and a New Zealand accent.

**Why did we search for clues?**

The crime-scene file was large. Searching for `CLUE` allowed us to extract relevant information without reading the entire file manually.

## 3. Inspect the membership records

We inspected the available membership files:

```bash
ls clmystery/mystery/memberships
```

The four membership records mentioned in the crime-scene clue were:

- `Rotary_Club`
- `Delta_SkyMiles`
- `Terminal_City_Library`
- `Museum_of_Bash_History`

Our reasoning was simple: if the membership cards belonged to the murderer, the murderer should appear in all four records.

### Find common names between two files

My tool for this stage was:

```bash
grep -F -x -f file1 file2
```

**Breakdown:**

- `-F`: Treat search patterns as fixed text, not regular expressions.
- `-x`: Match the entire line.
- `-f`: Read search patterns from a file. In this case `file1`
- `file2`: The file being searched.

This finds names from `file1` that also appear in `file2`.

### Find names common to all four membership records

We combined the searches using pipes:

```bash
grep -F -x -f clmystery/mystery/memberships/Rotary_Club \
clmystery/mystery/memberships/Delta_SkyMiles |
grep -F -x -f clmystery/mystery/memberships/Terminal_City_Library |
grep -F -x -f clmystery/mystery/memberships/Museum_of_Bash_History
```

**Why did we choose this approach?**

A pipe (`|`) passes the output of one command into the next command.

The first search finds names appearing in Rotary Club and Delta SkyMiles. We `pipe` this to the second filters get the names against Terminal City Library. Now we have names common in the three membership cards. The third filters the remaining names against Museum of Bash History.

Only names appearing in all four records remain.

We obtained **25 common names**.

### Save the results

Instead of repeating the search every time, we redirected the output into a file and save it there:

```bash
grep -F -x -f clmystery/mystery/memberships/Rotary_Club \
clmystery/mystery/memberships/Delta_SkyMiles |
grep -F -x -f clmystery/mystery/memberships/Terminal_City_Library |
grep -F -x -f clmystery/mystery/memberships/Museum_of_Bash_History \
> /tmp/all_four_members.txt

```


**What is `>`?**

It redirects command output into a file. If the file already exists, its contents are overwritten.

We checked the saved file to ensure i never missed something because i  will use this file as data source.

```bash
wc -l /tmp/all_four_members.txt
```

`wc -l` counts the number of lines. The result was:

```text
25
```
rember each person amkes a raw and `word count- wc`helps us count this.
We now had a saved list of 25 possible candidates.

## 4. Identify the male candidates

### Hint received

Hint 3 directed us to inspect the `people` and `vehicles` files to establish where Annabel lives.

We first inspected the people file:

```bash
head -n 15 clmystery/mystery/people
```

We discovered that it contains four fields:

| Field | Meaning |
|---|---|
| NAME | Person's name |
| GENDER | M or F |
| AGE | Person's age |
| ADDRESS | Street and line number |

Just an example record from my screenshot (maybe that why it took me 5 tries to pass this challange I was over documenting):

```text
Dato Rosengren   M   22   Mystic Street, line 477
```

The address tells us which street file to inspect and which line contains that person's record.

### Match the membership candidates against people

We ran:

```bash
grep -F -f /tmp/all_four_members.txt clmystery/mystery/people
```

This retrieved the people records for our 25 candidates.

**Why did we do this?**

The membership files only contained names. The people file provided additional information, particularly gender and address.

### Filter male candidates

The first attempt was:

```bash
grep -F -f /tmp/all_four_members.txt clmystery/mystery/people |
awk '$2 == "M"' > /tmp/male_candidates.txt
```

This returned zero records.

**Why did it fail?**

The names contain spaces, so `$2` did not reliably represent the gender field. It was part of the person's name.

Why i need the `gender`Recall in the clmystery/instructions we were told its a 6 Ft tall man. so People has the gender and this helps reduce from 25 to whatever. Sos my first try failed and i noted its because of the space in people name so `sed`will fail and so i ***chatGPT-ed*** and wallaah! 

We corrected the command:

```bash
grep -F -f /tmp/all_four_members.txt clmystery/mystery/people |
awk '$0 ~ /[[:space:]]M[[:space:]]/' > /tmp/male_candidates.txt
```

**Breakdown:**

- `grep` retrieves the 25 candidates from the people file.
- `awk` processes each line.
- `$0` represents the entire current line.
- `~` checks whether the line matches a regular expression.
- `[[:space:]]` matches whitespace.
- `M` identifies male records.
- `>` saves the results.

We verified the result:

```bash
wc -l /tmp/male_candidates.txt
```

Output:

```text
17
```

We had narrowed the 25 candidates down to **17 male candidates**.

## 5. Investigate street records

### Hint received

The `people` file contained an instruction explaining how to investigate someone's address:

- Open the corresponding street file in the `streets` directory.    Q: where is this file?
- Read the line number given in the person's address.       Q: whats the format of this file?
- If the line looks like gibberish, we are at the wrong house.  Q: Why would we store the gabbage anyway thanks whoever wrote this.

For example, Gia Mogawane's record showed:

```text
Gia Mogawane    M    37    Trident Street, line 330
```

We initially tried:

```bash
sed -n '330p' "clmystery/mystery/streets/Trident Street"
```

This failed because the street filenames use underscores instead of spaces. HOW? belowS

One thing we know somewhere in the `street` folder there is ***trident*** so We searched for the correct filename:

```bash
find clmystery/mystery/streets -iname '*trident*'
```

**Breakdown:**

- `find` searches for files and directories.
- `clmystery/mystery/streets` is where to search.
- `-iname` searches by filename, ignoring uppercase/lowercase differences.
- `'*trident*'` matches filenames containing `trident`.

**Output:**


```text
clmystery/mystery/streets/Trident_Street
```
We noticed the underscore in `Trident_Street`, instead of the space in `Trident Street`.

That is how we discovered the filename convention.

We then tried:

```bash
sed -n '330p' clmystery/mystery/streets/Trident_Street
```

The command returned no output.

We checked the file length:

```bash
wc -l clmystery/mystery/streets/Trident_Street
```

Output:

```text
300 clmystery/mystery/streets/Trident_Street
```

**What did we learn?**

The file has only 300 lines, so line 330 does not exist. This means Gia's address does not lead to a valid line in that street file. We should not conclude anything about his guilt from this alone.

## 6. Commands learned

| Command | Purpose |
|---|---|
| `pwd` | Display the current working directory |
| `ls` | List files and directories |
| `cat` | Display file contents |
| `head -n 15` | Display the first 15 lines |
| `grep -i` | Search without case sensitivity |
| `grep -n` | Display matching line numbers |
| `grep -F` | Search for literal text |
| `grep -x` | Match entire lines |
| `grep -f` | Read search patterns from a file |
| `awk` | Filter and process text |
| `find` | Locate files and directories |
| `sed -n '330p'` | Print a specific line |
| `wc -l` | Count lines |
| `>` | Redirect output into a file |
| `\|` | Pass output between commands |
| `touch` | Create a file or update its timestamp |

## 7. Current investigation checkpoint

| Investigation stage | Result |
|---|---:|
| Membership records intersected | 4 |
| Common membership names | 25 |
| Male candidates | 17 |
| Confirmed murderer | Not yet established |
| Annabel's address and testimony | Pending |
| Street investigations | Pending |

Temporary working files:

```text
/tmp/all_four_members.txt
/tmp/male_candidates.txt
```

## 8. Next steps

1. Investigate the 17 male candidates using their street records and line numbers.
2. Identify the records that contain meaningful information rather than gibberish.
3. Follow the relevant evidence to narrow down the murderer.
4. Use the Annabel clue and Hint 3 to identify her address and investigate her testimony.
5. Cross-check the evidence before submitting the final answer.

**Important:** We have narrowed the investigation, but the 17 men are still candidates, not confirmed suspects. The investigation is not complete.
Time is out the 4th time . so I will cook and next round its a bit faster 😎😒😁