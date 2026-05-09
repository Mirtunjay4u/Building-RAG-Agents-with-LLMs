# Minimal OpenUSD Lab: Composition with References

## Assumed NVIDIA OpenUSD exam objective

The prompt included `[PASTE STUDY GUIDE OBJECTIVE]`, so this lab uses a common beginner OpenUSD objective:

> Understand how a USD stage is built from layers and references, and debug simple composition problems.

## Topic in simple language

OpenUSD lets artists and technical teams describe a 3D scene in small text files called **layers**. A **stage** is the full scene you see after OpenUSD combines those layers.

A **reference** is a way for one USD file to bring in another USD file. Instead of copying the same chair, car, robot, or room into many scenes, you make the asset once and reference it wherever you need it.

### One analogy

Think of OpenUSD like a school binder:

- Each USD file is one sheet of paper.
- A stage is the whole binder opened together.
- A reference is a note that says, “Use the drawing from this other sheet here.”

If the note points to the wrong sheet, the final binder view is missing that drawing.

## Tiny USDA example

This tiny file defines one cube named `Box`:

```usda
#usda 1.0

def Cube "Box"
{
    double size = 2
}
```

USDA is the human-readable text form of USD. It is useful for learning because you can open it in a normal text editor.

## Lab files

This folder contains:

- `asset_box.usda` - the reusable asset.
- `working_scene.usda` - a scene that correctly references the asset.
- `broken_scene.usda` - a scene with one intentional reference mistake.

## Working example

Open `working_scene.usda` and notice this line:

```usda
prepend references = @./asset_box.usda@
```

That line tells OpenUSD to load `asset_box.usda` at the prim path `/World/ReferencedBox`.

Expected result:

- The stage has `/World`.
- Inside it, the stage has `/World/ReferencedBox`.
- `ReferencedBox` gets its cube data from `asset_box.usda`.

## Broken version

Open `broken_scene.usda` and notice this line:

```usda
prepend references = @./missing_asset_box.usda@
```

The file `missing_asset_box.usda` does not exist. The scene is asking OpenUSD to load an asset from the wrong path.

Expected problem:

- `/World/ReferencedBox` may appear as an empty placeholder.
- The cube data does not load.
- A USD tool may report an unresolved asset path or composition warning.

## How to debug the broken version

Use this beginner checklist:

1. **Read the error message.** Look for words like `unresolved`, `asset`, `reference`, or `not found`.
2. **Check the file path.** The broken scene points to `missing_asset_box.usda`.
3. **Check what files actually exist.** The correct file is `asset_box.usda`.
4. **Fix the reference.** Change `@./missing_asset_box.usda@` to `@./asset_box.usda@`.
5. **Reopen or recheck the stage.** The cube should now load from the referenced asset.

If USD command-line tools are installed, you can try:

```bash
usdchecker working_scene.usda
usdchecker broken_scene.usda
```

If `usdchecker` is not installed, you can still learn the idea by reading the USDA files as text.

## Five exam-style practice questions

Use these for self-study or oral review. Do not look up the answer until after you commit to a choice.

### Question 1

In OpenUSD, what is a reference mainly used for?

A. To bring another USD asset into the current stage  
B. To render final pixels  
C. To delete all weaker layers  
D. To convert a texture into geometry

### Question 2

A USD file says `@./chair.usda@`, but `chair.usda` is not in that folder. What is the most likely problem?

A. The reference path is wrong  
B. The cube size is too large  
C. The stage has too many cameras  
D. The file is using ASCII text

### Question 3

Why is USDA helpful for beginners?

A. It is human-readable text  
B. It only works with one 3D model type  
C. It automatically fixes all broken references  
D. It does not support layers

### Question 4

What is a stage in OpenUSD?

A. The composed scene created from one or more USD layers  
B. A single image file  
C. A graphics card driver  
D. A Python package installer

### Question 5

When debugging a missing referenced asset, what should you check first?

A. Whether the referenced file path matches a real file  
B. Whether the monitor brightness is high enough  
C. Whether the asset has a fancy material  
D. Whether the scene has exactly three lights

## Interactive quiz mode for the `[DOMAIN]` placeholder

The prompt included `[DOMAIN]`, so this lab assumes the domain is **OpenUSD composition basics**.

To quiz someone one question at a time:

1. Ask Question 1 only.
2. Wait for the learner's answer.
3. Explain why A, B, C, and D are right or wrong.
4. Then ask Question 2.
5. Continue until all five questions are complete.

Do not reveal the correct answer before the learner responds.
