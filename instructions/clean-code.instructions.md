---
description: "Clean code, SOLID, and maintainability guidelines for GitHub Copilot"
applyTo: "**/*.{py,cs,java,ts,tsx,js,jsx,rs,cpp,hpp,cc,c,h,sql,ipynb,yaml,yml}"
---

# Clean Code Instructions

Guidelines for writing clean, maintainable, testable, and scalable code.
Apply these principles regardless of language — Python, C#, Java, TypeScript, JavaScript, Rust, C++, C, etc.

---

## Naming

Names are the most-read part of code. Optimize for the reader, not the writer.

- **Be precise**: `userEmail` over `data`; `retryCount` over `n`; `isAuthenticated` over `flag`
- **Reveal intent**: the name should answer *why it exists* and *what it does*
- **One name per concept**: reuse the existing name for a concept. When two names look alike, make each name show how it differs.
- **Avoid noise words**: `UserInfo`, `TrackData`, `Manager`, `Helper`, `Utils` are red flags — be specific
- **Boolean names**: use `is`, `has`, `can`, `should` prefixes (`isEmpty`, `hasMetadata`, `canRetry`)
- **Collections**: use plural nouns (`tracks`, `playlistIds`); use singular for single items
- **Functions & methods**: start with a verb that describes the action (`fetch`, `build`, `calculate`, `find`, `validate`)
- **Constants**: use the idiom of your language (`MAX_RETRIES`, `MaxRetries`, `MAX_RETRIES`) — never inline magic literals

```python
# ❌ Bad
def process(d, f=False):
    data2 = []
    for x in d:
        if x[1] > 0:
            data2.append(x)
    return data2

# ✅ Good
def filter_matched_tracks(tracks: list[Track], include_skipped: bool = False) -> list[Track]:
    return [t for t in tracks if t.spotify_ref is not None or (include_skipped and t.spotify_ref == "SKIP")]
```

---

## Functions

- **Do one thing**: a function that does two things should be two functions
- **Keep them short**: aim for < 20 lines; if it needs scrolling, split it
- **Limit parameters**: > 3 parameters is a signal to introduce a config struct/object/record
- **No flag arguments**: a boolean parameter that changes behavior is two functions in disguise
- **Return early** (guard clauses): handle invalid/edge cases at the top, keep the happy path unindented

```java
// ❌ Bad: flag argument + deeply nested happy path
public boolean syncTrack(Track track, boolean force) {
    if (track != null) {
        if (force || track.getSpotifyRef() == null) {
            String result = matcher.match(track);
            if (result != null) {
                track.setSpotifyRef(result);
                return true;
            }
        }
    }
    return false;
}

// ✅ Good: guard clauses, no flag argument
public boolean syncTrack(Track track) {
    if (track == null) return false;
    if (track.getSpotifyRef() != null && !shouldForceSync(track)) return false;
    String result = matcher.match(track);
    if (result == null) return false;
    track.setSpotifyRef(result);
    return true;
}
```

---

## SOLID Principles

### S — Single Responsibility
Each class/module has exactly one reason to change.

```csharp
// ❌ Bad: one class does matching AND persistence
public class TrackMatcher {
    public Track? Match(LocalTrack track) { ... }
    public void SaveToDatabase(Track track) { ... }  // wrong responsibility
}

// ✅ Good: separate concerns
public class TrackMatcher {
    public Track? Match(LocalTrack track) { ... }
}
public class TrackRepository {
    public void Save(Track track) { ... }
}
```

### O — Open/Closed
Classes should be open for extension, closed for modification.
Prefer composition and polymorphism over `if/elif/else-if` chains keyed on type.

```typescript
// ❌ Bad: must modify this function to support a new source
function getTrackTitle(track: any): string {
    if (track.source === "local") return track.id3Title;
    else if (track.source === "spotify") return track.apiName;
    throw new Error("Unknown source");
}

// ✅ Good: each type owns its behavior
interface Track {
    readonly title: string;
}
class LocalTrack implements Track {
    get title() { return this.tags.title; }
}
class SpotifyTrack implements Track {
    get title() { return this.data.name; }
}
```

### L — Liskov Substitution
Subclasses must be usable wherever the base class is expected — no surprises.

- Never narrow preconditions or widen postconditions in overrides
- If a subclass must throw `NotImplementedException` / `UnsupportedOperationException` / panic for part of the interface, the abstraction is wrong — split it

### I — Interface Segregation
Keep interfaces small and focused. Clients should not depend on methods they don't use.

```java
// ❌ Bad: forces every track to implement Spotify-specific methods
public interface Track {
    String title();
    Map<String, Object> fetchAudioFeatures(); // not all tracks have this
}

// ✅ Good: split the interface
public interface Track {
    String title();
}
public interface RemoteTrack extends Track {
    Map<String, Object> fetchAudioFeatures();
}
```

### D — Dependency Inversion
High-level modules depend on abstractions, not concrete implementations.
Pass dependencies in; don't create them inside a function.

```rust
// ❌ Bad: hard-coded concrete type, impossible to test or swap
struct PlaylistSyncer {
    matcher: SpotifyMatcher,
}

// ✅ Good: depend on the trait
pub struct PlaylistSyncer<M: Matcher> {
    matcher: M,
}
impl<M: Matcher> PlaylistSyncer<M> {
    pub fn new(matcher: M) -> Self { Self { matcher } }
}
```

---

## DRY — Don't Repeat Yourself

Every piece of knowledge should have a single, authoritative representation.

- Extract duplicated logic into a named function — even if called only twice, if both usages encode the same concept
- Deduplicate configuration into constants or config objects
- Prefer data-driven structure over copy-pasted `if/else-if` blocks
- **Rule of three**: tolerate duplication once; refactor on the third occurrence

```csharp
// ❌ Bad: same normalization duplicated in two places
public void MatchByTitle(string query) {
    var q = query.ToLowerInvariant().Trim().Replace("-", " ");
    ...
}
public void SearchLibrary(string query) {
    var q = query.ToLowerInvariant().Trim().Replace("-", " ");
    ...
}

// ✅ Good: extracted once, named clearly
private static string NormalizeQuery(string query)
    => query.ToLowerInvariant().Trim().Replace("-", " ");
```

---

## Abstraction Levels

Each function should operate at a single level of abstraction.
Mixing high-level orchestration with low-level detail is hard to read and test.

```java
// ❌ Bad: mixes orchestration with low-level parsing details
public void importPlaylist(String path) throws IOException {
    List<String> lines = Files.readAllLines(Path.of(path)).stream()
        .filter(l -> !l.startsWith("#") && !l.isBlank()).collect(toList());
    List<Track> tracks = lines.stream().map(LocalTrack::new).collect(toList());
    Playlist playlist = spotifyClient.createPlaylist(tracks.get(0).title());
    ...
}

// ✅ Good: each level reads as a summary of the one below
public void importPlaylist(String path) throws IOException {
    List<Track> tracks = loadTracksFromM3u(path);
    Playlist playlist = createSpotifyPlaylist(tracks);
    syncTracksToPlaylist(playlist, tracks);
}
```

---

## Testability

Write code that is easy to test in isolation.

- **Inject dependencies** — never instantiate collaborators inside business logic
- **Avoid global state** — singletons are acceptable at the boundary, not deep in domain logic
- **Pure functions first** — prefer functions with no side effects; isolate I/O at the edges
- **Small units** — a function that does one thing is trivially testable
- **Avoid hidden coupling to filesystem, time, or network** — pass these as parameters or behind interfaces
- **Design for fakes/mocks** — if a class is hard to stub, its interface is probably too large

```typescript
// ❌ Hard to test: hidden dependency on the system clock
function isTokenExpired(expiry: Date): boolean {
    return new Date() > expiry;
}

// ✅ Easy to test: inject time as a parameter
function isTokenExpired(expiry: Date, now: Date = new Date()): boolean {
    return now > expiry;
}
```

---

## Error Handling

- **Be explicit**: catch specific exception/error types, never a bare catch-all
- **Fail fast**: validate inputs at function entry, before doing any work
- **Define domain exceptions**: use custom exception/error types for expected failure modes
- **Don't swallow errors**: if you catch, either handle or re-throw with context
- **Propagate context**: preserve the original cause/stack (`raise X from e`, `throw new X(msg, cause)`, `?`, etc.)

```rust
// ❌ Bad: swallows the error, caller has no idea what went wrong
fn load_track(path: &Path) -> Option<Track> {
    Track::from_path(path).ok()
}

// ✅ Good: propagate with context
fn load_track(path: &Path) -> Result<Track, TrackLoadError> {
    if !path.exists() {
        return Err(TrackLoadError::NotFound(path.to_owned()));
    }
    Track::from_path(path)
        .map_err(|e| TrackLoadError::ParseFailed { path: path.to_owned(), source: e })
}
```

---

## Complexity & Readability

- **Cyclomatic complexity**: aim for ≤ 5 per function; refactor when it grows
- **Nesting depth**: max 2–3 levels; use guard clauses, extracted helpers, or collection operations to flatten
- **Inline expressions**: use them for simple transformations; switch to a named variable or loop when logic needs explanation
- **Comments explain *why*, not *what***: the code describes what happens; a comment explains a non-obvious constraint, trade-off, or domain rule
- **Dead code**: delete it; version control is the history

```cpp
// ❌ Bad comment — restates the code
retry_count++;  // increment retry count

// ✅ Good comment — explains the non-obvious constraint
// Ring buffer size must be a power of 2 to allow cheap modulo via bitmask
static constexpr size_t BUFFER_SIZE = 1024;

// ✅ Good comment — explains the domain rule
// VAT is applied at invoice generation time, not here — keep this as the net amount
const double total = price * quantity;
```

---

## Scalability & Maintainability

- **Prefer immutability**: use `frozen=True` dataclasses, `record`, `final`, `const`, or `readonly` where the language supports it for value objects
- **Encapsulate change**: identify the parts most likely to change and hide them behind an interface
- **Avoid premature optimization**: write clear code first; optimize only when profiling shows a bottleneck
- **Configuration over hardcoding**: thresholds, limits, external URLs belong in config, not in logic
- **Consistent patterns**: pick one approach per problem domain and apply it throughout; inconsistency is its own form of complexity

```csharp
// ✅ Immutable value object using a record
public record TrackId(string Value);
```

---

## Module & Package Design

- **Single purpose per module/namespace**: a file named `utils`, `helpers`, or `misc` is always a sign of unclear ownership
- **Explicit public API**: use visibility modifiers (`public`/`internal`/`__all__`/`pub`) to clearly communicate what is part of the contract
- **Avoid circular dependencies**: if two modules need each other, extract the shared concept into a third
- **Flat is better than nested**: don't add sub-packages until the namespace genuinely needs it
- **Language-specific conventions**: follow the idioms of the language (`src/` layout in Rust, packages in Java, namespaces in C#, ES modules in TypeScript)
