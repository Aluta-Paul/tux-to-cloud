# Bash Scripting: Automating the Investigation of Multiple Records

This is a subsection of the main [CMD murders investigation](CMD-murders-investigation.md).

## Aim

We had 17 male candidates. I could manually open each person's street file and inspect the line number, but that would mean repeating the same process 17 times.

I had about 20 minutes. We could do it manually, but why spend the time when Bash can repeat the same steps for us?

The aim was to read each candidate, extract their name and address, build the correct street-file path, check that the record exists, and print the relevant line.

## 1. The script

The candidates were already saved in:

```bash
/tmp/male_candidates.txt
```

Each line followed this general structure:

```text
Gia Mogawane    M    37    Trident Street, line 330
```

Here is the corrected script we ended up using:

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

## 2. Understand the loop

```bash
while IFS= read -r record; do
    # Process one candidate
done < /tmp/male_candidates.txt
```

This is a `while` loop. It reads the file one line at a time and runs the commands inside the loop for each line.

| Part | Meaning |
|---|---|
| `while` | Starts a loop that continues while input can be read |
| `IFS=` | Prevents `read` from trimming leading/trailing whitespace or splitting the line |
| `read` | Reads one line |
| `-r` | Treats backslashes literally |
| `record` | Variable holding the current complete line |
| `done < file` | Supplies the file as input to the loop |

Why `IFS= read -r`? Our records contain multiple spaces. We want `record` to hold the full original line, not have `read` split it into separate variables or alter its whitespace.

## 3. Extract the name

```bash
name=$(echo "$record" | awk '{print $1, $2}')
```

- `echo "$record"` outputs the current record.
- `|` sends that output to `awk`.
- `awk '{print $1, $2}'` prints the first and second whitespace-separated fields.
- `$(...)` is command substitution: it captures the command's output and stores it in `name`.

Example result:

```text
Gia Mogawane
```

We use the first two fields because the names in this dataset have two parts. We do not use `$2` to identify gender: because names contain spaces,in some cases `$2` is the surname, not the gender field.

## 4. Extract the street name — and the correction we made

The first attempt used:

```bash
street=$(echo "$record" | sed 's/.*  *//' | sed 's/, line.*//' | tr ' ' '_')
```

This did not work properly. The problem was the oversoot ie `.*` pattern. It matched as much text as possible, so it removed too much of the record instead of leaving the street address.

We replaced it with:

```bash
street=$(echo "$record" | awk '{
    $1=""; $2=""; $3=""; $4=""
    sub(/^[[:space:]]+/, "")
    sub(/, line [0-9]+$/, "")
    gsub(/ /, "_")
    print
}')
```

Let's go through it.

### Remove the first four fields

```awk
$1=""; $2=""; $3=""; $4=""
```

`awk` treats whitespace-separated items as fields:
- `$1` = first name
- `$2` = surname
- `$3` = gender
- `$4` = age

Setting these fields to empty leaves the address behind.

### Remove leading whitespace

```awk
sub(/^[[:space:]]+/, "")
```

- `sub()` replaces the first match.
- `^` means the start of the text.
- `[[:space:]]+` means one or more whitespace characters.
- The replacement is empty, so the leading whitespace is removed.

### Remove the line reference

```awk
sub(/, line [0-9]+$/, "")
```

This removes the comma, the word `line`, and the number at the end.

A great example would be:

```text
Trident Street, line 330
```

becomes:

```text
Trident Street
```

### Convert spaces to underscores

```awk
gsub(/ /, "_")
```

`gsub()` replaces all matching spaces with underscores.

The final result is:

```text
Trident_Street
```

Why? The address in `people` uses spaces, but the actual street filenames use underscores and this script we know we will later have to reade the files.

## 5. Extract the line number

```bash
line=$(echo "$record" | awk '{print $NF}')
```

`$NF` means the **last field** in the current record.

For:

```text
Gia Mogawane    M    37    Trident Street, line 330
```

the last field is:

```text
330
```

We store that value in `line`.

## 6. Build the file path

```bash
file="clmystery/mystery/streets/$street"
```

This combines the directory path with the street variable.

For Gia, it becomes:

```text
clmystery/mystery/streets/Trident_Street
```

We use a variable because every candidate can have a different street.

## 7. Print a heading

```bash
echo "===== $name | $street | line $line ====="
```

This is just to make the output readable. Ok i ahd to add them because my output was so muc spaghetti.

The vertical bars are printed separators; they are not pipes in this command.

Example:

```text
===== Gia Mogawane | Trident_Street | line 330 =====
```

## 8. Check the file and line number

```bash
if [ -f "$file" ] && [ "$line" -le "$(wc -l < "$file")" ]; then
```

This check prevents us from trying to read a missing file or a line beyond the end of the file. Recall how the first test bash we were reading past the file size, LOL.

### First condition

```bash
[ -f "$file" ]
```

Checks whether the path exists and is a regular file.

### Second condition

```bash
[ "$line" -le "$(wc -l < "$file")" ]
```

Checks whether the requested line number is less than or equal to the file's total line count.

For example:
- Requested line: `330`
- Actual file length: `300`

Since 330 is greater than 300, the condition fails.

### What does `&&` mean?

Both conditions must be true:
1. The file exists.
2. The requested line is within the file.

### Why `wc -l < "$file"`?

- `wc -l` counts lines.
- `< "$file"` sends the file into the command as standard input.
- Using input redirection this way means `wc` prints the count without the filename.

## 9. Print the requested street record

```bash
sed -n "${line}p" "$file"
```

We had already used a fixed line number manually:

```bash
sed -n '330p' clmystery/mystery/streets/Trident_Street
```

Now the line number and file path are dynamic:
- `${line}` supplies the candidate's line number.
- `p` tells `sed` to print that line.
- `-n` suppresses automatic printing of every other line.

If `line` is `214`, Bash effectively runs:

```bash
sed -n '214p' "$file"
```

## 10. Handle missing records and continue

```bash
else
    echo "Record not found"
fi
```

If the file does not exist or the line is beyond the file's length, the script prints `Record not found`. Now you see why this script alone took me two active days, trying to be fancy anyway i enjoyed.

This does **not** mean the candidate is guilty or innocent. It only means we could not retrieve that referenced record using the file and line information available.

`fi` closes the `if` statement.

Finally:

```bash
done < /tmp/male_candidates.txt
```

This supplies the candidates file to the loop. The loop repeats until all its lines have been processed.

## 11. The overall flow

```text
/tmp/male_candidates.txt
        |
        v
Read one candidate with while read
        |
        v
Extract name, street and line number
        |
        v
Build the street-file path
        |
        v
Check that the file and line exist
        |
        +------ Valid ------> Print the street record
        |
        +------ Invalid ----> Print "Record not found"
```

## 12. Quick knowledge check

1. What does `record` contain during each loop iteration?
   - The person's name only
   - The entire current line from `male_candidates.txt`
   - Only the street name

2. Why do we use `gsub(/ /, "_")`?
   - To remove spaces
   - To convert the street name to lowercase
   - To replace spaces with underscores

3. What does `$NF` extract?
   - The age
   - The last field, which is the line number in this record
   - Every number in the record

4. Why check `wc -l` before using `sed`?
   - To check whether the requested line is within the file
   - To count the candidates
   - To identify male records

## Final takeaway

Don't memorise the whole script. Understand the pattern:

**Read a record → extract fields → construct a path → validate it → process the relevant data.**

That pattern is useful well beyond this murder mystery: log analysis, server administration, bulk file checks and other Linux automation tasks am yet to know thahts why i am looking for a J-O-B or i should just grep -i job /world/remotejobs LOL.
