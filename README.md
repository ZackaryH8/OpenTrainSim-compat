# OpenTrainSim compatibility

How well trains, routes and scenarios made for Train Simulator Classic work in
[OpenTrainSim](https://github.com/ZackaryH8/OpenTrainSim). Each [issue](https://github.com/ZackaryH8/OpenTrainSim-compat/issues?q=is%3Aissue)
covers one add-on: what works, what doesn't, and in which build. There is no code here.

This project is not affiliated with or endorsed by Dovetail Games or any add-on publisher.

Questions and chat: [Discord](https://discord.gg/9tQWc7UnmR)

## Report an add-on

1. [Search](https://github.com/ZackaryH8/OpenTrainSim-compat/issues?q=is%3Aissue) for it by name, closed issues too.
   If it is there, add a comment with your build number and what you saw.
2. If not, [open a report](https://github.com/ZackaryH8/OpenTrainSim-compat/issues/new/choose). Reports of
   add-ons that work well are useful too.

You don't need to know whether the add-on or OpenTrainSim is at fault. If the problem has nothing to do with a
particular add-on, report it in the [main repository](https://github.com/ZackaryH8/OpenTrainSim/issues/new/choose).

**Never upload game or add-on files**, such as models, textures, sounds, blueprints, scripts or `.ap` archives.
Screenshots are fine.

Steam locomotives are not supported yet, so please don't report them.

## Labels

| Label | Meaning |
|---|---|
| `compat: unconfirmed` | New report, not checked yet |
| `compat: broken` | Won't load, or crashes |
| `compat: loads` | Appears, but can't be driven or used properly |
| `compat: playable` | Usable, with faults you can see or hear |
| `compat: perfect` | No known differences from the original; the issue is closed |

`train`, `route` and `scenario` say what kind of add-on it is.

## For maintainers

- Keep one issue per add-on. Close repeats as duplicates.
- List the add-on's faults as a checklist in the issue's description.
- Once a fault is confirmed to be OpenTrainSim's, open an issue in the main repository and link it from the
  checklist as `ZackaryH8/OpenTrainSim#12`. One engine issue can serve many add-ons.
- When a fix is released, test again, update the label and note the build number.
