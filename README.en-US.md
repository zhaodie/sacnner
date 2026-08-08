

# scanner

In AWD competitions, we often encounter PHP WebShells.

This lightweight PHP security scanning tool written in Go is specifically designed to discover these backdoors and high-risk calls hidden in the source code.

## 🧠 Dual Engine: AST Taint Analysis + Signature Matching

This tool employs two detection approaches:

### 🚦 Dual Engine Detection Mechanism

1. **AST Taint Analysis Engine**

2. - Automatically tracks variable assignment and cross-line propagation,
   - Builds `Source → Sink` taint chains,
   - Accurately identifies `⚠️ Critical` vulnerabilities (e.g., `$_GET → eval()`).

3. **Signature Rule Engine (Signature Engine)**

4. - Built-in regex signatures for quick identification of obfuscated code and dangerous function calls,
   - Allows custom extension rules via `rule.json`,
   - Supports detection of obfuscated WebShells like `eval(base64_decode(...))`, `str_rot13`, and dynamic `$var()` calls.

------

### 🧩 Detection Capabilities

| Vulnerability Type          | Identification Example                                                     |
| --------------------------- | -------------------------------------------------------------------------- |
| **Arbitrary Code Execution**  | `eval($_POST['cmd']);` / `assert($_GET['x']);`                               |
| **Command Execution**      | `system($_REQUEST['shell']);` / `exec($_POST['cmd']);`                       |
| **File Read/Write** | `fopen($_GET['path'], "r");` / `file_put_contents($_POST['f'], ...)` |
| **File Inclusion**      | `include($_GET['file']);` / `require($_POST['p']);`                          |
| **Obfuscated Backdoor Detection**  | `@eval(base64_decode(...))` / `str_rot13 + explode + dynamic function call` |
| **Variable Function Call**  | `$func($_POST['payload']);`                                  |

### Feature Highlights

- 🔎 **Regex Signature Library**: Dual support for built-in + custom rules

- 🔄 **Cross-line Analysis**: Supports multi-line complex obfuscation detection (RE2 + full-file scan)

- ⚙️ **High Extensibility**: Quickly add dedicated detection rules via `rules.json`

- ⚡ **Concurrent Scanning**: `--workers` parameter supports multi-core parallel processing

- 📊 **Report Grading**:

- - ⚠️ Critical: Confirmed exploitable attack chains
  - ❓ Suspicious: Potentially dangerous calls requiring manual review

### 🚀 Usage

#### Run Scan

```
go run main.go --rules rule.json --workers 16 /path/to/php/source
```

#### Parameter Description

| Parameter     | Meaning                                        |
| ------------- | ---------------------------------------------- |
| `--rules`     | Path to custom rules file (JSON format)        |
| `--workers`   | Number of concurrent scanning threads          |
| `<path>`      | Project path to scan                           |

### 📂 Output Example

```
📂 Output Example
⚠️  [Critical] ./admin/upload.php
Line: 35
Chain: $_GET["path"] → fopen()
Hit critical function: fopen()
Risk Point: HTTP GET parameter "path" is controllable
Access Path: http://target_address/upload.php?path=/etc/passwd (GET)
Risk: Arbitrary file read
Protection Suggestion: Validate file path legitimacy, prevent user-controllable paths.
------------------------------------------------------------
❓  [Suspicious] ./class/Task.php
Clue: Hit custom rule "rot13_dynamic_function_call"
Possible Chain: $_REQUEST[...] → dynamic function call()
Suggestion: Detected obfuscated execution via `str_rot13` to construct and call function names. Please review manually.
------------------------------------------------------------
```

![img](image/0.png)

![img](image/0-20251116132614561.png)

### 🧩 Future Extensions

- Add AI model-assisted judgment (fuzzy detection of obfuscated backdoors)
- Provide HTML / JSON formatted report output
