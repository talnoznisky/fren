# 🥖 le fren 🥖

A minimal French → English command-line translator written in Go.

Examples:
- fren "bonjour tout le monde"  (inline translation)
- echo "bonjour" | fren         (stdin)
- fren -f input.txt             (file input)

The project is meant to be small but “real”: Go modules, internal packages, interfaces, HTTP client, config, and tests.

--------------------------------------------------------------------

1. Repository Structure

fren/
  go.mod
  go.sum

  cmd/
    fren/
      main.go               CLI entrypoint

  internal/
    config/
      config.go             env + flag config handling

    translator/
      translator.go         Translator interface + factory
      libre.go              LibreTranslate implementation

    io/
      input.go              read from args | stdin | file
      output.go             write result to stdout

  testdata/
    sample_fr.txt           sample French text

  README.md

Responsibilities:
- cmd/fren/main.go: parse flags → load config → build translator → read input → translate → print → error handling
- internal/config: combine defaults, environment variables, and CLI flags into one Config struct
- internal/translator: define Translator interface and concrete providers (start with LibreTranslate)
- internal/io: input/output helpers
- testdata/: sample text files for manual tests and future unit tests

--------------------------------------------------------------------

2. Goals and Scope

MVP:
- Binary: fren
- Input:
  - argument: fren "bonjour"
  - file: fren -f file.txt
  - stdin: echo "bonjour" | fren
- Output: translated English text
- Backend: LibreTranslate (public instance or self-hosted)

Non-goals for v1:
- Offline translation
- Auto language detection
- Multiple target languages
- JSON output, TUI, concurrency
- Multiple providers (those can be added later)

--------------------------------------------------------------------

3. Learning Resources

Use these links as needed:

Install Go:
[x] https://go.dev/dl/

Go basics, hello world, running code:
[x] https://go.dev/doc/tutorial/getting-started

Go modules:
[x] https://go.dev/doc/tutorial/create-module

Command-line args example:
[ ] https://gobyexample.com/command-line-arguments

Command-line flags example:
[ ] https://gobyexample.com/command-line-flags

flag package reference:
https://pkg.go.dev/flag

HTTP client example:
https://gobyexample.com/http-client

net/http documentation:
https://pkg.go.dev/net/http

JSON encoding/decoding:
https://pkg.go.dev/encoding/json

LibreTranslate API:
https://github.com/LibreTranslate/LibreTranslate#api

General examples:
https://gobyexample.com/

--------------------------------------------------------------------

4. Step-by-Step Build Plan

[ ] Step 1 — Initialize the module
- mkdir fren
- cd fren
- go mod init github.com/yourname/fren
- create cmd/fren/main.go with a simple print to verify go run ./cmd/fren works

[ ] Step 2 — Input handling
- internal/io/input.go defines ReadInput(args, filePath, stdin)
- Logic:
  1. if file provided: read file
  2. else if args exist: join args into one string
  3. else read stdin
  4. else error
- wire this in main.go after parsing flags

[ ] Step 3 — Configuration
- internal/config/config.go defines Config struct: Provider, APIKey, BaseURL
- Defaults:
  Provider = "libre"
  BaseURL  = "https://libretranslate.com"
- Load from environment:
  fren_PROVIDER
  fren_API_KEY
  fren_BASE_URL
- Override with CLI flags (provider, api-key, base-url)
- main.go calls config.Load(...) after flag.Parse()

[ ] Step 4 — Translator Interface
- internal/translator/translator.go:
  interface Translator { Translate(ctx, text) (string, error) }
  New(cfg) returns the appropriate translator implementation
- For now only "libre" is supported

[ ] Step 5 — LibreTranslate Implementation
- internal/translator/libre.go implements:
  struct LibreTranslator { httpClient, baseURL, apiKey }
  Translate():
    - POST json payload containing q, source="fr", target="en", format="text"
    - endpoint: baseURL + "/translate"
    - decode translatedText from JSON response
- uses net/http and encoding/json

[ ] Step 6 — main.go wiring
- Parse flags
- Build config
- translator.New(config)
- io.ReadInput(flag.Args(), fileFlag, os.Stdin)
- translator.Translate(ctx, input)
- io.PrintTranslation(os.Stdout, result)
- Handle errors with non-zero exit code

[ ] Step 7 — Tests
- internal/io/input_test.go for ReadInput:
  - args only
  - file only
  - stdin only
  - no input
- Fake translator in tests for smoke tests

--------------------------------------------------------------------

5. Usage

fren "bonjour tout le monde"
echo "bonjour" | fren
fren -f testdata/sample_fr.txt

Environment configuration:

export fren_PROVIDER=libre
export fren_BASE_URL=https://libretranslate.example.com
export fren_API_KEY=your-key

fren "bonjour"

--------------------------------------------------------------------

6. Future Improvements

- Flags for source-language and target-language
- JSON output
- Per-line streaming translation
- Additional providers (DeepL, Google)
- Offline translation provider
- Config files
- Better error messages and timeouts

--------------------------------------------------------------------

7. Suggested Learning Flow

1. Do the official Go getting-started tutorial
2. Build the minimal CLI in main.go
3. Add input handling
4. Add config
5. Add Translator interface and stub implementation
6. Implement LibreTranslate HTTP calls
7. Add tests as needed

