# LLM-based Code Clone Detection (LICCA dataset)

This project uses an LLM (GPT-3.5 Turbo via the legacy `openai==0.28` Python library) to classify **pairwise code clones** from the LICCA repository test dataset.

It:
- clones the SumProd repo
- loads source files from a dataset folder
- generates all file pairs
- prompts the model to decide whether pairs are clones (Type I–IV + IV-CoT prompt styles)
- prints the model’s response per pair

## Project Structure

- `SumProd/` – cloned external repository
- `/sumProd/SumProdC/` – e.g., input C files used for pairing
- `main.ipynb` / `main.py` – notebook/script that performs loading + inference (rename as needed)

## Requirements

- Python 3.8+
- Git
- OpenAI key set as an environment variable

### Python dependencies

### Note: This code utilizes the older OpenAI Python SDK (0.28) with the openai library.ChatCompletion.create(...)

### Note: Changing the temperature parameter may affect the results, as it controls determinism. Lower values make the model more deterministic, and the higher values encourage diversity. Range is [0,1]

```bash
pip install openai==0.28

import openai

import os

git clone https://github.com/LukaVrankovic/SumProd

folder_path = "sumProd/SumProdC"
code_files = [f for f in os.listdir(folder_path) if
os.path.isfile(os.path.join(folder_path, f))]

contents = {}
for filename in code_files:
    file_path = os.path.join(folder_path, filename)
    with open(file_path, 'r', encoding='utf-8', errors='ignore') as f:
    contents[filename] = f.read()
examples = []
for i in range(len(code_files)):
    for j in range(i + 1, len(code_files)):
        examples.append({
        "file_a": code_files[i],
        "file_b": code_files[j],
        "function_a": contents[code_files[i]],
        "function_b": contents[code_files[j]]
    })

export OPENAI_API_KEY="YOUR_KEY_HERE"

prompt_template = """ You are a code similarity expert. Determine if the following two functions, written in the same language, are clones. Focus on whether they perform the same task.
Function A ({}): {}
Function B ({}): {}
Type I": You are a code comparison expert. Determine whether the following two functions are exact clones of each other. Ignore whitespace and comments.
Type II": You are a software engineer. Check whether the following two functions perform the same task, even if their variable or function names are different. Ignore formatting differences.
Type III": You are a code clone detection expert. Determine whether the two functions below implement the same logic, even if one of them includes additional lines, small conditionals, or print statements. Do not let minor differences affect your judgment.
Type IV": You are an expert in functional equivalence. Analyze whether the two functions below produce the same outputs for the same inputs, even if they use different structures (e.g., loop vs recursion). Respond with YES or NO based on their semantic behavior.
Type IV-CoT": You are an expert in functional equivalence. Analyze whether the two functions below produce the same outputs for the same inputs, even if they use different logic (e.g., recursion vs iteration). First, compare the inputs and outputs. Then, consider how each function transforms its input. Finally, decide if their behavior is equivalent. Answer with YES if they are clones, NO if they are not. Don't write the explanation
"""

results = []
for ex in examples:
    prompt = prompt_template.format(
      ex["file_a"], ex["function_a"],
      ex["file_b"], ex["function_b"]
    )
response = openai.ChatCompletion.create(
 model="gpt-3.5-turbo",
 messages=[ {"role": "user", "content": prompt} ],
 temperature=0
)
answer = response["choices"][0]["message"]["content"].strip()
results.append({
  "pair": (ex["file_a"], ex["file_b"]),
  "response": answer
```
This is the simplest way to print the results on screen.
```
for r in results:
    print(f"[{r['pair'][0]}] vs [{r['pair'][1]}] → {r['response']}")
})
```
 However, I recommend saving it to a file, e.g., in the csv format: 

```
csv_file = "clone_detection_results.csv"

with open(csv_file, mode="w", newline="", encoding="utf-8") as f:
    writer = csv.writer(f)

    # header
    writer.writerow(["file_a", "file_b", "response"])

    # rows
    for r in results:
        writer.writerow([
            r["pair"][0],
            r["pair"][1],
            r["response"]
        ])

print(f"Results saved to {csv_file}")

```
## Print results

Example: [fileA.c] vs [fileB.c] → YES

Example [fileB.c] vs [fileC.c] → NO

### How it Works

Collect files from:

/sumProd/ 

Read file contents into memory.

Generate all pairs (i, j) where i < j.

For each pair, build a prompt that asks the model to judge clone similarity across:

### Note: This is the basic prompt that you start with, instead of the improved one.
```
prompt_template = """
You are a code similarity expert. Determine if the following two functions, written in the same(or different for cross-language) language, are clones.
Focus on whether they perform the same task.

Function A ({}):
{}
Function B ({}):
{}

Answer with YES if they are clones, NO if they are not. Don't write the explanation
"""
```

Type I (exact clone ignoring whitespace/comments)

Type II (same task; renamed identifiers allowed)

Type III (same logic; minor additions allowed)

Type IV (semantic equivalence)

Type IV-CoT (structured reasoning, but final output only)

### Note1: For cross-language detection, change the: "Written in the same language, are clones." to: "Written in a different language, are clones." 

### Note2: For cross-language detection, e.g., change the code above to:

```
folder_path_1 = "/sumProd/sumProdC/"
folder_path_2 = "/sumProd/sumProdScheme/"

c_files = [f for f in os.listdir(folder_path_c) if os.path.isfile(os.path.join(folder_path_c, f))]
scheme_files = [f for f in os.listdir(folder_path_scheme) if os.path.isfile(os.path.join(folder_path_scheme, f))]

contents_c = {}
for filename in c_files:
    file_path = os.path.join(folder_path_c, filename)
    with open(file_path, 'r', encoding='utf-8', errors='ignore') as f:
        contents_c[filename] = f.read()

contents_scheme = {}
for filename in scheme_files:
    file_path = os.path.join(folder_path_scheme, filename)
    with open(file_path, 'r', encoding='utf-8', errors='ignore') as f:
        contents_scheme[filename] = f.read()

examples = []
for c_file in c_files:
    for s_file in scheme_files:
        examples.append({
            "file_a": c_file,
            "file_b": s_file,
            "function_a": contents_c[c_file],
            "function_b": contents_scheme[s_file]
        })

```
### Note 3: This prompt was used to try to improve results in the Java programming language. 

```
prompt_template = """
You are a Java clone detection expert. Compare the following two methods.
Determine whether they perform the same overall function.

Function A ({}):
{}
Function B ({}):
{}
Ignore:
- formatting, whitespace, and comments
- different variable or method names
- different access modifiers
- logging or print statements
- minor control flow reordering

Consider:
- whether the methods produce the same outputs for the same logical inputs
- equivalent method calls, object interactions, or data transformations
- use of fields, constructors, or getters/setters that represent the same logic

Answer only YES if they are clones (functionally equivalent), NO otherwise.
"""

```

## Notes / Limitations

Pairwise comparison scales as O(n²) (since there are many pairs when you have many files).

Model responses depend on the prompt engineering and model behavior.

Results are not “ground truth”; they are LLM judgments and should be compared against tools like LICCA.
