# How I built Lila with AI agents

Lila is a free, source-available 3D app for making game assets, with a pipeline made for Unreal Engine. It covers modelling, UVs, sculpting, texturing, rigging and animation. I'm the only developer. I'm a network gameplay engineer with over 10 years of C++, and I used Maya for 14 years. Lila is the app I wanted to use instead.

I'm available for remote work: [email me](mailto:jaredtaylor.99@gmail.com).

I started in October 2026 and build it with Claude Code. This is where it was two months in, on 23 December:

| | |
|---|---|
| Commits | 3,213 |
| App and extension code | about 1.1 million lines, mostly C++20, not counting third-party code |
| Automated test cases | about 5,100 |
| Public alpha | 40 releases since 16 November |
| Tester feedback on Discord | 101 posts, 86 solved |

## Measured against Maya

I timed Lila against Maya 2026.3 on the same machine with the same model, which has 13.5 million triangles. The timings are from late October and early November:

| Task | Maya | Lila |
|---|---|---|
| Import the OBJ file | 55.3 s | 6.6 s |
| Import it as FBX | 48.7 s | 5.4 s |
| Subdivide it once | 42.4 s | 19.9 s |
| Draw a shaded frame | 11.9 ms | 3.7 ms |
| Read all 6.75 million vertex positions into Python (numpy) | 13.7 s | 22 µs |

Lila is faster because it has a better architecture for the hardware people use today:

- **Scene graph:** like Maya, Lila has a [dependency graph](https://lila-3d.github.io/docs/#/faq?id=is-lila-built-on-a-dependency-graph), so an edit only recomputes what depends on it. Lila has a single evaluator that is always parallel. Maya has an older serial one and a parallel one that falls back to serial for nodes that aren't safe.
- **Work inside one mesh:** a single huge mesh is also split across the CPU cores. That is where the import and subdivide times come from.
- **Drawing:** GPU profiling showed that reading vertex data was the slowest part of a frame. I had the layout changed so a shaded frame reads much less of it.
- **Python:** Lila gives numpy [direct access](https://lila-3d.github.io/docs/#/python-threads?id=get-mesh-data-fast) to the positions already in memory, while Maya's usual API copies them. That makes Lila over 600,000 times faster here. Maya also has a less common route that takes 0.022 s, and Lila is still about 990 times faster than that.

Maya is still faster at some things, and those are in the [full results](https://lila-3d.github.io/docs/#/performance).

## Replacing old software with AI agents

Maya first shipped in 1998. Software that old has to protect decades of files, plugins and habits, so its foundations are very hard to change. Starting again used to need a large team and years of work, and most companies couldn't justify it.

AI agents change that cost. In two months, one engineer working with agents built a new foundation that beats Maya in most of the tests I published. Lila is still an alpha and doesn't do everything Maya does. But the hardest part to change in old software is its foundation, and that part is already faster.

Replacing old software also means bringing people's work across. Lila imports Maya scenes and runs many Maya Python and MEL scripts, so a studio doesn't have to start from nothing.

I think a lot of older software can be replaced this way. It takes an engineer who has used the old software enough to see its problems, and who can tell when the new design is right.

## People are using it

I had almost no following when I released Lila. I tried one ad to see if it would matter, and cancelled it because it made no difference. It's an early alpha, and the download page warns about crashes. The installer isn't code-signed either, so Windows warns that it might put your PC at risk, and you have to click through that to install it.

**People in 44 countries have installed it anyway**, and about one in four (33 of 139) opened it again a week or more after their first day. That counts installs that share usage statistics and are at least a week old.

14 testers have posted feedback on Discord, and six of them have posted nine times or more.

## Letting agents use the app

Everything in Lila is a command, and there are more than 1,200 of them. Menus, hotkeys, Python scripts and agents all run the same ones. When I add a feature for artists, agents can use it too, and their edits can be undone like anyone else's. Agents connect through a built-in MCP server.

Lila also comes with nine skills of its own, which teach an agent how to do things like modelling, materials, geometry nodes and terrain in Lila. One menu item sets up the server and the skills in a project, and it supports eight agents including Claude Code, Codex and Cursor.

The harder part was letting an agent see what it had done. A screenshot can hide a gap between two parts or a hole in a mesh, so I spent part of December on better feedback:

- **Scene changes:** after each call, Lila lists the objects that changed and whether their meshes are still clean.
- **Targets:** an agent can state the size, polygon budget and contacts an object should have. Later replies say which targets are off.
- **Contact checks:** Lila reports which objects cross, touch or have a small gap between them.
- **Views:** agents can capture the viewport, a turntable or only the objects they are working on. They can also try up to six versions of a script and compare them in one image.
- **Failed scripts:** if a script fails partway, Lila undoes what it did and reports the error.

Each agent can also run its own copy of Lila without a window, so several can work at once without touching my scene. I test all this with modelling tasks that are checked by script, and log the calls, tokens and cost of each run.

## How a feature gets finished

I decide what gets built, how it should work for an artist, and whether it's good enough. Large features start as a written plan. The agents write most of the code and tests, and I review the changes before they are pushed. With more than 3,000 commits, that doesn't mean I read every line. It mostly means I test the changes in the app.

When an agent says a feature is finished, I use it on my own real projects. I send back what I want changed, and we repeat that until it meets my exact spec. I make game assets myself, so that is also the standard I think users expect.

Passing tests isn't enough. Quad Remesh rebuilds a sculpt with clean polygons, and over one run of changes its test scores improved while the edge loops around a character's mouth disappeared. I went back to the earlier version. Remesh changes are now compared side by side on real models.

## A design I rejected

Lila can generate the streets of a town. The agent's first design built each street as its own strip of mesh, then patched the gaps where streets met. It kept producing holes, spikes and overlaps at junctions, and each time the agent tuned the patches.

After several rounds I rejected the approach, because the design itself was the problem. Separate strips don't share edges, so each junction was a special case. I had the agent replace it. The new version merges all the road shapes into one region first and builds the mesh from that, so streets and junctions share the same edges. Curbs come from the outline of the region.

## Skills I built for the agents

A skill is a set of instructions, references and scripts that an agent loads before a certain kind of work. When I correct an agent on something that will come up again, the correction goes into a skill or a project rule so later sessions follow it. I use these two the most on Lila:

- **UX:** the agent has to list every control in a panel, how often it's used and what's wrong with the layout before it changes any code. It's allowed to remove, merge and move controls. Without that, agents tended to polish a cluttered layout and leave the clutter.
- **Docs:** the agent writes for someone who wants to get a feature working quickly. It checks that the commands and menu paths on a page really exist, and scripts flag wordy or machine-sounding sentences.

## Working in parallel

Several agents often work on the codebase at once, each with its own build folder. In November I built [Clod](https://github.com/Vaei/clod), a Windows app for running many Claude Code sessions side by side. It shows which sessions need an answer from me, and I can queue a prompt to run when another session finishes.

![Clod with nine Lila sessions in the sidebar and one open](assets/images/clod_screenshot.webp)

## Getting users to report problems

Crash reports, usage statistics and in-app issue reports tell me what to fix.

No crash reports arrived from the first releases. Sending one was easy to miss, because the button was one of several in the crash window and only appeared if you had turned reports on. I had the window redesigned so "Send Report and Restart Lila" is the first thing you see, and Lila now asks about crash reports once at startup. About 110 have arrived since. You can still choose not to send them, and names and file paths are removed first.

## "Check issues"

When I type "check issues", an agent reads the new reports on Discord and GitHub. It investigates each one, fixes what it can and tells the reporter what happened. Feature requests come to me first.

"Check issues overnight" repeats the check every hour while I sleep, and also looks at crash reports in Sentry and usage statistics in PostHog. Overnight the agent doesn't change any code. It finds the likely cause, writes up a proposed fix, and asks the reporter for details if it needs them. I go through the proposals in the morning and choose what gets fixed.

## What I learned

The agents are fast, but they don't know when something is wrong. Knowing that takes engineering experience, and using the app for real work.

They also don't understand how people want to interact with software. That takes an experienced human who owns the vision and keeps iterating on the software until it feels right to use.

[Try Lila](https://lila-3d.github.io) · [Source](https://github.com/lila-3d/Lila) · [Where I stand on AI](https://lila-3d.github.io/docs/#/ai)

## Work with me

I'm available for remote contracts or full-time work, from New Zealand. You can [email me](mailto:jaredtaylor.99@gmail.com) or see my other work at [vaei.github.io](https://vaei.github.io).
