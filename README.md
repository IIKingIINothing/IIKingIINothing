# Christian Lunsford

I direct AI agents to build 3D work, software and research, and I test where they fail. AI writes nearly all of the code and makes nearly all of the pictures. I set the goals, choose between options and decide what is released.

| Project | What it shows |
|---|---|
| [SceneWarden](https://github.com/IIKingIINothing/scenewarden) | In a small controlled test, wrong AI edits with no warning fell from 10 of 36 to 1 of 36 |
| [SceneContract](https://github.com/IIKingIINothing/scenecontract) | Finds parts that stop moving together after a 3D export that the standard validator passes |
| [ink-sdk fix](https://github.com/LimeGS/ink-sdk/pull/74) | A fault that silently showed out of date pictures, fixed in someone else's open source project |

## SceneWarden

**An AI edit can do what you asked and still break something you didn't mention.**

SceneWarden makes the AI write down what it may touch before it edits a Blender scene. Then it compares the whole scene before and after, and reports anything else that changed.

I had it tested against the same AI working without it, on 12 tasks with hidden side effects. A separate AI session that never saw the tool wrote and graded them.

| 36 edits each way | AI alone | With SceneWarden |
|---|---:|---:|
| Right edits | 26 | 33 |
| Wrong edits with no warning | 10 | 1 |
| Right edits a person still had to check | 0 | 16 |

In a third test, OpenAI's Codex got every edit right with and without SceneWarden, so it made no difference there.

The first version didn't help, and [that result is published too](https://github.com/IIKingIINothing/scenewarden#does-it-help). This is a small test on made up scenes, and the same family of AI built the tool, wrote the tasks and did the edits. The repository has the plan, the scripts, the verdicts and the analysis.

## SceneContract

**The door opens. In the exported file, its handle stays behind.**

[![In Blender the handle turns with the door. In the exported file the door opens without it](https://raw.githubusercontent.com/IIKingIINothing/scenecontract/3b6022f/docs/delivery.gif)](https://github.com/IIKingIINothing/scenecontract)

This clip works in Blender. After a normal glTF export the handle is left up to 824 mm away. Blender gives no warning, and the standard glTF validator reports no errors. [SceneContract](https://github.com/IIKingIINothing/scenecontract) opens each door, measures the parts that should follow, and reports the ones that don't.

[Version 2.5.0](https://github.com/IIKingIINothing/scenecontract/releases/tag/v2.5.0) is the first official release. It is early, and I am its only user so far. On 14 scenes broken on purpose it caught 10 by default and 12 with the matching options. The [evaluation](https://github.com/IIKingIINothing/scenecontract/blob/main/docs/evaluation.md) covers the misses, and the README has the commands to run it yourself.

## A fix merged into ink-sdk

[ink-sdk](https://github.com/LimeGS/ink-sdk) is an open source tool that looks for ink in CT scans of ancient scrolls. Its render cache could return an old picture after the scan data had changed, with no warning. In one test on real scroll data, 13.4% of the pixels were out of date.

[The fix](https://github.com/LimeGS/ink-sdk/pull/74) was merged in December 2026. Claude did the investigation, code and tests. The [first version](https://github.com/LimeGS/ink-sdk/pull/60) lists who checked what, and what the fix still can't detect.

## Marlowe Row

| Basalt Cay | Alder House |
|---|---|
| ![A resort pavilion open to a pool and the sea](images/basalt-cay.jpg) | ![A timber house in snow at dusk with its windows lit](images/alder-house.jpg) |

I founded [Marlowe Row](https://marlowerow.com), an architectural visualization studio in Michigan. AI does nearly all of the modeling, lighting, rendering and scripting under my direction. These are two of [ten studio concepts](https://marlowerow.com/work). The sites are invented, and none was commissioned.

## Work with me

I'm open to remote work in AI-assisted 3D production, Blender pipelines and 3D asset checking. The best way to reach me is the [studio contact page](https://marlowerow.com/contact).
