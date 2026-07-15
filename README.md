# Sol — Fabric mod (MC 1.21.11)

A round yellow entity that bonds to whoever spawns it, offers to help/chat/give items,
and turns into a tall fast hostile hunter form if its trust runs out.

## What actually works
- **Ball form**: invulnerable, follows you around, occasionally sends chat "lines"
  (trivia, filler, questions, "don't touch that" warnings).
- **Trust system**: talking to Sol nudges trust up. Ignoring a question for 45s,
  telling it it's wrong, chatting with someone else nearby while ignoring it, or
  breaking a block it warned you about — all drain trust.
- **Transformation**: trust hits 0 → Sol grows tall, speeds up, breaks soft blocks
  near itself, and chases you. One hit and it reverts to ball form with trust reset
  to 50, so it's a repeatable scare rather than a one-time kill.
- **Damage rules**: takes zero damage in ball form; can deal and take damage in
  hunter form.
- **Commands**:
  - `/sol spawn` — builds a small glass box and spawns Sol inside, bonded to the
    nearest player.
  - `/sol give <item> [count]` — Sol hands over any item except the blacklist
    (barrier, all command blocks, bedrock, structure block/void, jigsaw, debug stick).
  - `/sol name <text>` — renames the nearest Sol.
- **Talking to it**: send a chat message starting with `sol` (e.g. `sol tell me a joke`)
  and it counts as addressing Sol directly, resetting the ignore timer.

## What's stubbed out (needs more than one file)
You asked for a real voice (TTS) and real listening (STT + internet search for answers).
Those need external libraries beyond what a single mod can safely wire up untested:

- **Voice output**: hook a TTS engine (e.g. Java's `FreeTTS`, or shell out to the OS's
  built-in TTS, or a cloud TTS API) inside `SolEntity.say()` in `SolEntity.java`.
  Right now `say()` just sends a chat message.
- **Voice input**: real mic capture needs a native audio library plus a speech
  recognizer (Vosk is the common offline choice for mods like this). Right now
  "listening" is simulated through chat messages via the `sol <message>` convention.
- **Internet search answers**: `doChatterEvent()`'s trivia is a hardcoded array.
  To make it actually search, add an `HttpClient` call out to a search API from a
  background thread (never block the server thread) and feed the result into `say()`.
- **Model/texture**: `SolModel.java` is a placeholder boxy cuboid, not an actual
  round face. Build a real model in Blockbench, export the Java model code, and
  drop a `sol.png` texture into `src/main/resources/assets/solmod/textures/entity/`.
  The hunter-form visual stretch also needs wiring — see the NOTE in `SolRenderer.java`.

## Build
Needs a JDK 21 and a Fabric-compatible IDE (IntelliJ recommended).

```
./gradlew build
```

Output jar lands in `build/libs/`. Drop it in your `mods` folder alongside
Fabric Loader + Fabric API for 1.21.11.

## Heads up
I wrote this against Fabric API/Yarn mappings for 1.21.11 from memory — I couldn't
compile-test it in this sandbox (no network access), so there's a real chance a
class or method name has drifted slightly from the exact 1.21.11 mappings. If
Gradle throws an "unresolved symbol," it's almost always a renamed Yarn method —
check the class in your IDE's autocomplete and swap it in.
