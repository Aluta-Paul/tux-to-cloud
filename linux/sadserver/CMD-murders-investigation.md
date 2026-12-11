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

## A. Commands learned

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

## B. Current investigation checkpoint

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

## 5.1. Next steps

1. Investigate the 17 male candidates using their street records and line numbers.
2. Identify the records that contain meaningful information rather than gibberish.
3. Follow the relevant evidence to narrow down the murderer.
4. Use the Annabel clue and Hint 3 to identify her address and investigate her testimony.
5. Cross-check the evidence before submitting the final answer.

**Important:** We have narrowed the investigation, but the 17 men are still candidates, not confirmed suspects. The investigation is not complete. Some fun witout te timer!
Time is out the 4th time . so I will cook and next round its a bit faster 😎😒😁

# SadServers – The Command Line Murders Investigation (Continuation)

## 6. Automate the street investigation

We had 17 male candidates. We could manually open each person's street file and inspect the line number, but that would take time and repeat the same steps.

Instead, we used a Bash loop to process every candidate in `/tmp/male_candidates.txt`.

The first version of the script i was cooked: 
https://github.com/Aluta-Paul/tux-to-cloud/blob/master/linux/sadserver/CMD-murders-investigation.md 


this street extraction did not work as intended:

```bash
street=$(echo "$record" | sed 's/.*  *//' | sed 's/, line.*//' | tr ' ' '_')
```

The `.*` is greedy. It matches as much as possible, so the command removed too much of the record. We corrected the extraction by using `awk` to remove the first four fields (first name, surname, gender and age), leaving the address.

The corrected script was:

```bash
while IFS= read -r record; do
    name=$(echo "$record" | awk '{print $1, $2}')

    street=$(echo "$record" | awk '{
        $1=""; $2=""; $3=""; $4=""
        sub(/^[[:space:]]+/, "")
        sub(/, line [0-9]+$/, "")
        gsub(/ /, "_")
        print
    }')

    line=$(echo "$record" | awk '{print $NF}')

    file="clmystery/mystery/streets/$street"

    echo "===== $name | $street | line $line ====="

    if [ -f "$file" ] && [ "$line" -le "$(wc -l < "$file")" ]; then
        sed -n "${line}p" "$file"
    else
        echo "Record not found"
    fi
done < /tmp/male_candidates.txt
```

This gave us one repeatable process for all 17 candidates.

A few things to remember:
- `while IFS= read -r record` reads one complete line at a time.
- `name` takes the first two fields because the names in this file have a first name and surname.
- The `awk` block clears fields 1–4, trims the leftover leading spaces, removes `, line N`, and changes spaces in the street name to underscores.
- `line` takes the last field, which is the line number.
- `file` builds the path to the relevant street file.
- The `if` checks that the street file exists and that the requested line is within the file.
- `sed -n "${line}p"` prints only the required line.

**Why the file and line checks matter:** some candidates returned `Record not found`. That does not prove they were innocent or guilty. 

## 7. Follow the evidence, not every possible lead

### The Annabel records

The café clue described a woman named Annabel with blond spiky hair and a New Zealand accent.

We searched the people file:

```bash
grep "Annabel" clmystery/mystery/people
```

There were four records. We followed the street references for the possible witnesses:
- Annabel Sun's interview said she had brown hair and was not from New Zealand.
- Oluwasegun Annabel was male, so he was not the café witness.
- Annabel Fuglsang was male and had brown hair.
- Annabel Church was not able to identify the shooter, but gave us a useful vehicle clue: a blue Honda with a registration beginning `L337` and ending in `9`.

This took us down a few paths, but it was useful to separate what a witness actually confirmed from what we were assuming. We did not find a confirmed match for the café description among those four records.

- We followed each street reference and read the interviews, only to discover that none matched the full description.
- We spent time investigating Annabel Church as a possible witness, can i tell you how disapointed i was at the greps output ... Like Annabel was teh first lady we knew in tis case, turns out 
- she could not identify the shooter. Her getaway-car description turned out to be more useful than her identity.

**Lesson:** A person can provide useful evidence without being the witness we are looking for. We had to separate the identity clue from the vehicle clue rather than force the two together.

### Search the vehicle records

The `vehicles` file stores each vehicle as a block of lines, rather than one complete record per line. That is why a plain `grep` for a make, colour or plate did not show the full vehicle details.

We inspected the structure with:

```bash
head -n 15 clmystery/mystery/vehicles
```

Then used `-A 5` to show the five lines after each matching plate am not about to just read one line. initially we used `-C 5`but it was to much info so: 

```bash
grep -A 5 "L337" clmystery/mystery/vehicles
```

This returned several possible vehicles. We focused on the blue Hondas whose plates began with `L337` and ended in `9`.

Two male owners stood out:
- **Joe Germuska** – blue Honda, plate `L337DV9`, height 6'2".
- **Jeremy Bowers** – blue Honda, plate `L3375A9`, height 6'1".

Both matched the broad vehicle description and the minimum height clue.

### Compare the membership evidence

We checked Jeremy against the four membership files. He appeared in three, but not in `Museum_of_Bash_History`.

Joe appeared in all four membership lists. This made Joe the stronger match to the wallet clue. I wount lie i was about to make excemption for Jeremy like maybe tat one membersip is what he would join after killin person X.

We also checked their street interview references:
- Joe's street record pointed to interview `29741223`, which said he was not available to interview.
- Jeremy's interview `9620713` said his home was empty and neighbours believed he had recently left on a trip. The interview described him as a suspect until other suspects could be eliminated; it did not prove guilt.

We briefly searched the crime-scene file for the two names:

```bash
grep -in -E "Joe Germuska|Jeremy Bowers" clmystery/mystery/crimescene
```

Neither name appeared. eart ache!!! That search did not help distinguish them, so we moved on rather than spending more time on it.

## 8. Final result

The strongest evidence pointed to **Joe Germuska**:
- He was male and taller than six feet.
- He owned a blue Honda with a plate matching the witness's description.
- He appeared in all four membership lists associated with the wallet.

Jeremy also matched the height and vehicle clues, but he did not appear in all four membership lists.

We submitted Joe Germuska and the challenge accepted the answer.

To save and verify the answer:

```bash
echo "Joe Germuska" > ~/mysolution
md5sum ~/mysolution
```

```
md5sum ~/mysolution
```

This calculates the **MD5 checksum (hash)** of the file `mysolution` in your home directory.

Let's break it down:

| Part          | Meaning                                              |
| ------------- | ---------------------------------------------------- |
| `md5sum`      | Calculates an MD5 hash of a file's contents.         |
| `~`           | Represents your home directory (e.g. `/home/admin`). |
| `/mysolution` | The file named `mysolution`.                         |

When we ran it, we got:

```
9bba101c7369f49ca890ea96aa242dd5  /home/admin/mysolution
```

- If the hashes match, the file contents match the expected contents (with extremely high confidence).
- If they differ, something in the file is different — and could you imagine tat even an extra space or missing newline can change the hash. I dont want to say i tested this as well but I did.

**Important:** MD5 is a checksum, not encryption. It does not hide or protect the contents of the file. It is useful here for verifying that we submitted the expected answer.


**Lesson:** a lead is not proof. Use each clue to filter candidates, verify the evidence, and avoid treating missing records or an inconclusive interview as proof of guilt.

## 9. Updated investigation checkpoint

| Stage | Result |
|---|---:|
| Membership lists intersected | 4 |
| Names common to all four lists | 25 |
| Male candidates | 17 |
| Candidates batch-checked against street records | 17 |
| Vehicle clue followed | Blue Honda; plate starts `L337`, ends `9` |
| Strongest match | Joe Germuska |
| Challenge result | Passed |



## *10. Commands Used and Why**

| Command                      | Why we used it                                                                |
| ---------------------------- | ----------------------------------------------------------------------------- |
| `grep -in "CLUE" crimescene` | Find all marked clues in the crime-scene file.                                |
| `grep "Annabel" people`      | Find people with Annabel in their names.                                      |
| `sed -n '40p' file`          | Print a specific line from a file.                                            |
| `cat file`                   | Read an entire interview or text file.                                        |
| `grep -F -x -f file1 file2`  | Find exact full-line matches between membership lists.                        |
| `wc -l file`                 | Count the number of lines or candidates.                                      |
| `awk`                        | Extract specific fields from structured text records.                         |
| `tr ' ' '_'`                 | Replace spaces with underscores to match street filenames.                    |
| `while IFS= read -r record`  | Loop through a file, processing one record at a time.                         |
| `if [ -f "$file" ]`          | Check whether a file exists.                                                  |
| `wc -l < "$file"`            | Count lines in a file before accessing a specific line.                       |
| `sed -n "${line}p" "$file"`  | Dynamically print the relevant street record.                                 |
| `head -n 15 file`            | Inspect the beginning of a file to understand its structure.                  |
| `grep -A 5 "L337" vehicles`  | Find matching registration plates and display the vehicle details below them. |
| `grep -F "name" people`      | Find an exact name in the people file.                                        |
| `md5sum ~/mysolution`        | Calculate the answer file's checksum to verify it against the expected value. |

### **Final lessons**

1. **Understand the data before searching it.** File structure determines which commands and options are useful.
2. **Combine commands to narrow results.** `grep`, `awk`, `sed` and `wc` become much more powerful when used together.
3. **Automate repetitive work.** A Bash loop saved us from manually investigating 17 candidates. talk of bein fancy!!


**The biggest takeaway:** Linux command-line investigation is not about memorising hundreds of commands. It is about understanding the problem, selecting the right tools, combining them effectively then you hope you did not make spaghetti by verifying the result and definetly TUX is some FUN in tears.