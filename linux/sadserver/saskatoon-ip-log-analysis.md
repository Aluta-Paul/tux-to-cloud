
# SadServers – Saskatoon: Counting IPs

**Level:** Easy  
**Type:** Do  
**Focus:** Linux text processing, regular expressions, log analysis, sorting and counting

## 1. Problem

A web server access log is available at:

```bash
/home/admin/access.log
```

Each line represents an HTTP request. The requester's IP address is the first column of each line.

**Objective:** Find the IP address responsible for the highest number of requests and write it to:

```bash
/home/admin/highestip.txt
```

The correct IP appears **482 times**.

## 2. Investigation

### Step 1: Inspect the log file

We first need to understand the folder structure and where we are :

```bash
pwd  # Print Working Dir

ls -R # an overview of file structure
```

Then now we can check that the file exists and inspect its contents.

```bash
ls -lh /home/admin/access.log
```
Before i drill deaper i see the file the task wants us to store the finding is already created and so i need to check its content to ensure we dont overwrite it
```bash
cat /home/admin/highestip.txt
```
It was empty. so lets start the task.


View the first few entries:

```bash
head /home/admin/access.log

head -n 5 /home/admin/access.log # just first 5 to see the structure in depth
```

Now we have establish the structure of the log file.

### Step 2: Extract IP addresses

There are two approaches to extracting IP addresses.

**Approach A: Using awk (Guru way)**
Since we are told its in the first RAW and we established indeed.

```bash
awk '{print $1}' /home/admin/access.log
```

Explanation:
- `awk` processes text line by line.
- `$1` represents the first field.
- but remember that by default, awk separates fields using whitespace.

This is the simplest approach because the challenge specifies that the IP address is the first column.

**Approach B: Using grep with regular expressions**
Because we saw that the IP adress are IPV4. then we can shine alittle bit with REGEX

```bash
grep -oE '([0-9]{1,3}\.){3}[0-9]{1,3}' /home/admin/access.log
```

Explanation:
- `grep` searches for patterns in text.
- `-o` prints only the matching portion.
- `-E` enables extended regular expressions.
- `[0-9]{1,3}` matches between one and three digits.
- `\.` matches a literal dot.
- `([0-9]{1,3}\.){3}` matches three groups of digits followed by dots.
- The final `[0-9]{1,3}` matches the last group of digits.

- FORMAT: xxx.xxx.xxx.xxx if the digits were not IP address and so we have something like XXXX.X.X.X Fail cause the first digit is 4 and we said only 3 digited numbers.

This extracts IPv4-looking addresses wherever they appear in the log.

**Note:** This regex identifies IPv4-looking patterns but does not validate that each octet is within the valid IPv4 range of 0–255.

### Step 3: Count occurrences

I will try to use the two methods throughout this solution.

Once the IP addresses have been extracted, group identical addresses and count their occurrences.

**Using awk extraction:**

```bash
awk '{print $1}' /home/admin/access.log | sort | uniq -c
```

**Using grep extraction:**

```bash
grep -oE '([0-9]{1,3}\.){3}[0-9]{1,3}' /home/admin/access.log | sort | uniq -c
```

How it works:

1. `sort` places identical IP addresses next to each other.
2. `uniq -c` counts consecutive identical entries.

**Important:** `uniq` only detects consecutive duplicates. This is why sorting is necessary before using it. without the sorting we then uniq gives you gabage GIGO.

### Step 4: Identify the IP with the most requests

Sort the results numerically in descending order.

recall we have all the unique ip addresses grouped and counted so a second sort will see the most occuring group.

**Using awk:**

```bash
awk '{print $1}' /home/admin/access.log | sort | uniq -c | sort -nr | head
```

**Using grep:**

```bash
grep -oE '([0-9]{1,3}\.){3}[0-9]{1,3}' /home/admin/access.log | sort | uniq -c | sort -nr | head
```

Explanation:

- `sort -n` sorts numerically.
- `sort -r` reverses the order.
- `sort -nr` places the highest count first.
- `head` displays the top results.

Expected winning entry:

```text
482 66.249.73.135
```

The first column represents the number of requests, while the second is the IP address.

Do not try to count the unique at the `grep`level ie `grep -ocE '([0-9]{1,3}\.){3}[0-9]{1,3}' /home/admin/access.log ` because this will count all the IP address so you get the total number of lines in the log file
- Always understand what a command counts, not just what its output looks like.
| SN | Command   | Purpose               |
| -- | ------ | --------------------------- |
| 1 | grep -c  | Count matching lines   |
| 2  | grep -o | Print individual matches |


### Step 5: Save the result

Extract the IP address from the highest-count entry and write it to the required file.

The output follows this structure:

```text
482  xxx.xxx.xxx.xxx
...
```

The first column is the request count, while the second is the IP address.

**Using awk:**

```bash
awk '{print $1}' /home/admin/access.log | sort | uniq -c | sort -nr | head -1 | awk '{print $2}' > /home/admin/highestip.txt
```

**Using grep:**

```bash
grep -oE '([0-9]{1,3}\.){3}[0-9]{1,3}' /home/admin/access.log | sort | uniq -c | sort -nr | head -1 | awk '{print $2}' > /home/admin/highestip.txt
```

Both commands extract the IP with the highest request count and save it to the required file.

### Step 6: Verify the solution

Check the saved IP:

```bash
cat /home/admin/highestip.txt
```

Expected result:

```text
66.249.73.135
```

Count how many times it appears in the original access log:

```bash
grep -c -F -f /home/admin/highestip.txt /home/admin/access.log
```

Expected result:

```text
482
```


### Understanding the Verification Command

```bash
grep -c -F -f /home/admin/highestip.txt /home/admin/access.log
```

**What each part means:**

| Component | Meaning |
|---|---|
| `grep` | Searches for matching text in a file |
| `-c` | Counts matching lines instead of displaying them |
| `-F` | Treats the search pattern as fixed text, not a regex |
| `-f` | Reads search patterns from a file |
| `/home/admin/highestip.txt` | File containing the IP address to search for |
| `/home/admin/access.log` | Original log file being searched |

**How it works:**

1. `grep` reads the IP address from `highestip.txt`.
2. `-F` ensures the IP is treated literally. This is important because IP addresses contain dots (`.`), which have special meanings in regular expressions.
3. It searches for that IP in `access.log`.
4. `-c` returns the number of matching lines.

Expected output:

```text
482
```

**Important:** `grep -c` counts matching lines, not individual occurrences. This works here because each access log line contains one request and one requester IP.

### Alternative 1: Using grep with a literal IP

You can also provide the IP directly instead of reading it from a file.

```bash
grep -c -F "66.249.73.135" /home/admin/access.log
```

Here, `-F` treats the IP as literal text.

### Alternative 2: Using awk

```bash
awk '$1 == "66.249.73.135" {count++} END {print count+0}' /home/admin/access.log
```

Explanation:

- `$1` accesses the first column.
- `==` checks whether it matches the specified IP.
- `count++` increments the counter for every match.
- `END` executes after the entire file has been processed.
- `count+0` ensures that zero is printed if no matches are found.

### Alternative 3: Using grep and wc

```bash
grep -F "66.249.73.135" /home/admin/access.log | wc -l
```

Explanation:

- `grep -F` finds lines containing the literal IP.
- `|` passes the matching lines to the next command.
- `wc -l` counts the number of lines received.

### Key Takeaway

There are several ways to verify the frequency of an IP address:

| Method | Main concept |
|---|---|
| `grep -c -F -f` | Count matching lines using a pattern file |
| `grep -c -F` | Count matching lines using a literal pattern |
| `awk` | Count records using conditional logic |
| `grep | wc -l` | Count matching output lines |

**basic lesson:** Verification is not just checking whether a command ran successfully. It is independently confirming that the result satisfies the expected condition.
- There are many ways to kill a RAT. just dont blow the whole house.


You can also verify the SHA1 checksum:

```bash
sha1sum /home/admin/highestip.txt
```

Expected checksum:

```text
6ef426c40652babc0d081d438b9f353709008e93
```

## 3. Understanding a Common grep Mistake

During the investigation, the following command was attempted:

```bash
grep -ocE '([0-9]{1,3}\.){3}[0-9]{1,3}' access.log | sort -r
```

Output:

```text
10000
```

Why did this happen?

The combination of `-o` and `-c` can be misleading.

- `-o` prints each individual match.
- `-c` counts matching lines, not individual matches.

Since the access log contains 10,000 lines, grep returned 10,000.

**Correct approach:** Remove `-c` so that grep outputs each match separately, then use `sort` and `uniq -c` to count them.

```bash
grep -oE '([0-9]{1,3}\.){3}[0-9]{1,3}' access.log | sort | uniq -c
```

## 4. Alternative: Counting Directly with awk

Awk can also perform counting using associative arrays without requiring `uniq`.

```bash
grep -oE '([0-9]{1,3}\.){3}[0-9]{1,3}' access.log | awk '{count[$1]++} END {for (ip in count) print count[ip], ip}' | sort -nr | head -1
```

Explanation:

- `count[$1]++` creates an associative array indexed by IP address.
- Each occurrence increments that IP's counter.
- `END` executes after the entire input has been processed.
- `for (ip in count)` iterates through the unique IP addresses.
- `sort -nr` ranks the results by frequency.

This demonstrates another way to aggregate data using awk.

## 5. One-Line Solutions

**Recommended – awk:**

```bash
awk '{print $1}' /home/admin/access.log | sort | uniq -c | sort -nr | head -1 | awk '{print $2}' > /home/admin/highestip.txt
```

**Alternative – grep and regex:**

```bash
grep -oE '([0-9]{1,3}\.){3}[0-9]{1,3}' /home/admin/access.log | sort | uniq -c | sort -nr | head -1 | awk '{print $2}' > /home/admin/highestip.txt
```

## 6. DevOps cheatsheet/ Handtools for todays task

| Command | Purpose |
|---|---|
| `head` | Inspect the beginning of a file |
| `awk` | Extract fields and process structured text |
| `grep` | Search text using patterns |
| `grep -o` | Print individual matches |
| `grep -E` | Enable extended regular expressions |
| `sort` | Organise data alphabetically |
| `sort -n` | Sort numerically |
| `sort -nr` | Sort numerically, highest first |
| `uniq -c` | Count consecutive duplicate lines |
| `grep -c` | Count matching lines |
| `sha1sum` | Verify file integrity using a checksum |
| `>` | Redirect output into a file |
| `\|` | Pass output from one command to another |

## 7. Key Takeaways

- **Regular expressions:** `grep -E` can extract specific patterns from unstructured text.
- **Field extraction:** `awk` is useful when the data follows a predictable column structure.
- **Sorting before counting:** `uniq` requires identical entries to be adjacent.
- **Verification:** Always validate the output against the expected condition.

**My approach:**

Inspect → Extract → Aggregate → Rank → Save → Verify.
