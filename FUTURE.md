# Possible future work

## Secret scrubber for screenshots

Status: idea, not started.

### The problem

The `screenshot` tool sends the pixels of a window to the agent as they are. A
password field that shows its dots is safe, but these things are not:

- A field with "show password" turned on.
- An API key, token or private key on a web page, in a text editor or in a
  terminal.
- A recovery code, a credit card number or a one-time code.

`snapshot` already hides secrets: it does not give the value of a `secure`
element or of a field that `type_secret` typed into. `screenshot` must give
the same protection.

### What exists now

- `Element::secure` (`crates/elements/src/element.rs`) marks a password field.
  All three sources set it:
  - AT-SPI: the `password_text` role (`crates/sources/src/atspi.rs`).
  - Chrome over CDP: `<input type="password">` (`crates/sources/src/cdp/tree.rs`).
  - crownui apps: the `secure` state (`crates/sources/src/crownui.rs`).
- `Element::bounds` is in the window's **logical** coordinates. A screenshot
  is in **device** pixels, so multiply the bounds by the output scale.
- `TypedFields::picture_access` (`crates/daemon/src/typed_fields.rs`) already
  refuses a screenshot of a window that a secret was typed into. That is
  correct but blunt: the agent loses the whole window.
- `Source::Ocr` is in the element model, but no OCR source exists.
- `Daemon::screenshot` (`crates/daemon/src/daemon.rs`) gets a `Picture`
  (packed RGBA) from the compositor, or a PNG from the browser, and then
  writes the PNG. This is the place to scrub, before the PNG is made.

### Proposed design, in layers

Do the layers in this order. Each layer adds protection, and layer 1 alone
covers most cases at almost no cost.

1. **Blur from the element tree (about 0 ms extra).**
   - Get the elements of the window with `elements_of`. `snapshot` uses the
     same call, and it is already fast.
   - Blur each element that is `secure`, and each field that `type_secret`
     filled.
   - Also blur each element whose `name` or `value` matches a secret pattern
     (see the pattern list below).
   - Pixelate or fill the rectangle. Do not use a light blur, because a light
     blur can be reversed for short text.
   - Then `picture_access` can allow the screenshot with the field blurred,
     and does not have to refuse the whole window.

2. **OCR for windows that have no accessibility tree (about 50–300 ms).**
   - Terminals (kitty), games and some Electron apps give no text. For these,
     run OCR on the picture, match the secret patterns on the recognized
     lines, and blur the boxes of the matches.
   - Candidate: the `ocrs` crate. It is pure Rust, uses small models (about
     10 MB) and runs on the CPU.
   - Run it only when the window has no element tree, or when a setting says
     so. A screenshot happens only when the agent asks for one, not on every
     frame, so this cost does not make the desktop slow.
   - Load the model once and keep it in the daemon. Do not load it for each
     screenshot.

3. **A small local model: not recommended.**
   - Secrets have a known shape, so patterns find them more reliably than a
     model does. A model also needs OCR first, so it adds cost to layer 2 and
     gives little more.
   - Consider a model only to find text that is "personal" (addresses, names),
     which is not part of this task.

### Secret patterns (first list)

- Private key blocks: `-----BEGIN ... PRIVATE KEY-----`.
- Known key prefixes: `sk-`, `sk-ant-`, `ghp_`, `gho_`, `github_pat_`,
  `glpat-`, `xoxb-`, `xoxp-`, `AKIA` (AWS access key), `AIza` (Google API key).
- JSON Web Tokens: three base64url parts with dots between them, starting
  `eyJ`.
- `password=`, `passwd:`, `secret:`, `token:`, `api_key=` followed by a value.
- Credit card numbers that pass the Luhn check.
- Long random strings: 32 or more characters of base64 or hex with high
  entropy. This one can mark harmless text, so use it only together with a
  keyword nearby, or put it behind a setting.

### Tests to write

- A `secure` element in a picture is pixelated at the correct scaled
  rectangle, and the rest of the picture does not change.
- Each pattern above is found. Normal text ("the secret garden", a git commit
  hash) is not found.
- A screenshot of a window with a typed secret succeeds, and the field is
  blurred. Today the screenshot is refused.
- OCR layer: a picture of a terminal that shows `ghp_...` gives a blurred box
  at that line.
