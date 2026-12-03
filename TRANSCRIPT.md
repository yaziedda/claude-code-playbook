# Full Transcript: Claude Code Practical Tips & Tricks (Boris Cherny, Anthropic)

Speaker: Boris Cherny (Member of Technical Staff at Anthropic, Creator of Claude Code)
Source: [x.com/jmnzdev/status/2127865665017295044](https://x.com/jmnzdev/status/2127865665017295044)
Duration: 27:52
Indonesian summary: [README.md](./README.md)
Indonesian transcript: [TRANSCRIPT_ID.md](./TRANSCRIPT_ID.md)

---

## Intro & What Is Claude Code?

**[00:01]** Hello. Hey, everyone. I'm Boris. I'm a member of technical staff here at Anthropic, and I created Claude Code. I'm here to talk to you a little bit about some practical tips and tricks for using Claude Code. It's going to be very practical. I'm not going to go too much into the history, or the theory, or anything like this. Before we start, actually, can we get a quick show of hands, who has used Claude Code before? Yeah. All right, that's what we like to see.

**[00:31]** For everyone that didn't raise your hands, I know you're not supposed to do this while people are talking, but if you can open your laptop and type this, this will help you install Claude Code just so you can follow along for the rest of the talk. All you need is Node.js; if you have it, that should work. You don't have to follow along, but if you don't have it yet, this is your chance to install it so you can follow along. So what is Claude Code?

**[01:12]** Claude Code is a new kind of AI assistant. There have been different generations of AI assistants for coding. Most of them have been about completing a line at a time, completing a few lines of code at a time. Claude Code is not for that. It's fully agentic. So it's meant for building features, for writing entire functions, entire files, fixing entire bugs at the same time. And what's kind of cool about Claude Code is it works with all of your tools, and you don't have to change out your workflow.

**[01:43]** You don't have to swap everything to start using it. So you can use whatever IDE you use, if you use VS Code, or if you use Xcode, or if you use JetBrains IDEs. There are some people at Anthropic that you can't pry Vim from their cold dead hands, and they use Claude Code because Claude Code works with every single IDE, every terminal out there. It'll work locally, over remote SSH, over `tmux`, whatever environment you're in, you can run it. It's general purpose.

**[02:17]** And this is something where if you haven't used existing assistants in the past, it can be kind of hard to figure out how to get started, because you open it up and you just see a prompt bar and you might wonder, "What do I do with this? What do I type in?" It's a power tool, so you can use it for a lot of things. But also because it can do so much, we don't try to guide you towards a particular workflow, because really, you should be able to use it however you want as an engineer.

---

## Initial Setup Tips

**[02:44]** As you open up Claude Code for the first time, there are a few things that we recommend doing to get your environment set up, and these are pretty straightforward:
- Run `/terminal-setup`. This will give you `Shift+Enter` for newlines, so you don't have to do backslashes to enter newlines. It makes it a little bit nicer to use.
- Do `/theme` to set light mode, dark mode, or Daltonized themes.
- You can do `/install-github-app`. Today we announced a GitHub app where you can mention `@claude` on any GitHub issue or pull request. To install it, just run this command in your terminal.
- You can customize the set of allowed tools that you can use so you're not prompted for it every time. This is pretty convenient. For stuff that I'm prompted about a bunch, I'll definitely customize it in this way so I don't have to accept it every time.

**[03:38]** And something that I actually do is, for a lot of my prompts, I won't hand-type them into Claude Code. If you're on macOS, you can go into your System Settings under Accessibility -> Dictation, and you can enable it. Something I do is just hit the dictation key twice, and you can just speak your prompt. It helps a lot to have specific prompts, so this is actually pretty awesome. You can just talk to Claude Code like you would another engineer, and you don't have to type a lot of text.

---

## Tip #1: Start with Codebase Q&A

**[04:07]** So when you're starting out with Claude Code, it's so free-form and it can do everything, what do you start with? The thing I recommend above everything else is starting with Codebase Q&A: just asking questions about your codebase. This is something that we teach new hires at Anthropic. On the first day in technical onboarding, you learn about Claude Code, you download it, you get it set up, and then you immediately start asking questions about the codebase.

**[04:31]** In the past, when you were doing technical onboarding, it's something that taxes the team a lot. You have to ask other engineers on the team questions, you have to look around the code, you have to figure out how to use the tools. This takes a long time. With Claude Code, you can just ask Claude Code, and it'll explore the codebase and answer these kinds of questions. At Anthropic, onboarding used to take about two or three weeks for technical hires; it's now about two or three days.

**[04:56]** What's also kind of cool about Q&A is we don't do any sort of indexing. So there's no remote database with your code. We don't upload it anywhere. Your code stays local. We do not train generative models on the code. So it's there, you control it, there are no indices or anything like this. And what that means is also there's no setup: you download it, you start it, there's no indexing, you don't have to wait, you can just use it right away.

**[05:21]** This is a technical talk, so I'm going to show some very specific prompts and very specific examples that you can use to hopefully improve and uplevel your Claude Code experience. Some kinds of questions that you can ask are: "How is this particular piece of code used?" or "How do I instantiate this thing?" And Claude Code won't just do a text search and try to answer this. It'll often go a level deeper and try to find examples of how this class is instantiated and used, giving you a much deeper answer, something you would get out of a wiki or documentation instead of just `Cmd+F`.

**[05:49]** Something that I do a lot also is ask it about Git history. For example: "Why does this function have 15 arguments? And why are the arguments named this weird way?" I bet in all of our codebases you have some function or class like this. Claude Code can look through Git history and figure out how these arguments got introduced, who introduced them, what the situation was, and what issues those commits linked to. It'll look through all this and summarize it. You don't have to tell it in all this detail. You just say "look through git history" and it will know to do this. The reason it knows it, by the way, is not because we prompted it to. There's nothing in the system prompt about looking through Git history. It knows it because the model is awesome, and if you tell it to use Git, it'll know how to use Git.

**[06:34]** So we're lucky to be building on such a good model. I often ask about GitHub issues. It can use web fetch to fetch issues and look up context on issues too, and this is pretty awesome. And this is something that I do every single Monday in our weekly standup: I ask, "What did I ship this week?" Claude Code looks at the Git log, it knows my username, and it'll just give me a nice readout of everything I shipped. And I'll just copy and paste that into a doc somewhere.

**[07:06]** So yeah, that's tip number one. For people that have not used Claude Code before, or if you're showing it to someone for the first time onboarding your team, the thing we definitely recommend is: start with codebase Q&A. Don't start by using fancy tools, don't start by editing code. Just start by asking questions about the codebase. That'll teach people how to prompt, and it'll start teaching them this boundary of what Claude Code can do versus what you need to hold its hand with a little bit more: what can be one-shotted, what can be two-shotted or three-shotted, and what you need to use interactive mode for in a REPL.

---

## Editing Code, Planning & Workflows

**[07:26]** Once you're pretty comfortable with Q&A, you can dive into editing code. This is the next thing. And the cool thing about using an LLM in an agentic way is you give it tools and it's just like magical. It figures out how to use the tools. With Claude Code, we give it a pretty small set of tools, not a lot: it has a tool to edit files, a tool to run bash commands, a tool to search files. And it'll string these together to explore the code, brainstorm, and finally make edits. You don't have to prompt it specifically to use this tool and that tool. You just say "do this thing" and it'll figure out how to string them together in the right way.

**[08:22]** There are a lot of ways to use this. Something I like to do sometimes is, before having Claude jump in to write code, I'll ask it to brainstorm a little bit or make a plan. This is something we highly recommend. Something I see sometimes is people take Claude Code and ask it, "Hey, implement this enormous 3,000-line feature." Sometimes it gets this right on the first shot, but sometimes what happens is the thing it builds is not at all the thing you wanted.

**[08:49]** The easiest way to get the result you want is to ask it to think first: "Brainstorm ideas, make a plan, run it by me, ask for approval before you write code." You don't have to use plan mode or any special tools to do this. All you have to do is ask Claude and it'll know to do this. Just say "before you write code, make a plan." That's it.

**[09:10]** This is also a really common incantation that I use: `"commit push pr"`. There's nothing special about it, but Claude is smart enough to interpret this. It'll make a commit, create a branch, push it to the branch, and make a pull request for me on GitHub. You don't have to explain anything. It'll look through the code, look through the history, look through the Git log by itself to figure out the commit format and all that stuff, and make the commit and push it the right way. Again, we're not system-prompting it to do this; it just knows how to do this. The model is good.

**[09:36]** As you get a little bit more advanced, you're going to want to start plugging in your team's tools. This is where Claude Code starts to really shine. There are generally two kinds of tools. One is bash tools. As an example, I just made up this `barley-cli` (this isn't a real thing), and you can say "use this CLI to do something" and tell Claude Code to use `--help` to figure out how to use it. If you find yourself using it a lot, you can also dump this into your `CLAUDE.md` (which we'll talk about in a bit) so Claude can remember this across sessions. This is a common pattern we follow at Anthropic and see external customers use too. And same thing with MCP: Claude Code can use bash tools and MCP tools. Just tell it about the tools, add the MCP tool, tell it how to use it, and it'll start using it. This is extremely powerful because when you start using Claude Code on a new codebase, you can give it all the tools your team already uses, and Claude Code can use them on your behalf.

**[10:50]** There are a few common workflows. One is the one I talked about already: do a little bit of exploration, do a little bit of planning, and ask me for confirmation before you start to write code.

**[10:59]** These other two on the right are extremely powerful. When Claude has some way to check its work, for example by writing unit tests, or screenshotting in Puppeteer, or screenshotting the iOS Simulator, then it can iterate. This is incredible because if you give it a mock and say "build this web UI", it'll get it pretty good, but if you have it iterate two or three times, often it gets it almost perfect. So the trick is: give it some sort of tool that it can use for feedback to check its work, and based on that, it will iterate by itself and you're going to get a much better result. Whatever your domain is (unit tests, integration tests, screenshots for apps or web), just give it a way to see its result, and it'll iterate and get better.

**[11:54]** So these are the next steps: teach Claude how to use your tools and figure out the right workflow, whether you want Claude to jump in and code, brainstorm and make a plan, or iterate, so you know how to prompt Claude to do what you want.

---

## Context, `CLAUDE.md`, Slash Commands & Config Hierarchy

**[12:05]** As you go deeper, beyond tools, you want to start giving Claude more context. The more context, the smarter the decisions will be, because as an engineer working in a codebase, you have a ton of context in your head about your systems, all the history, and everything else.

**[12:22]** There are different ways to do this. The simplest one is what we call `CLAUDE.md`. `CLAUDE.md` is a special filename. The simplest place to put it is in the project root, the same directory you start Claude in. That'll get automatically read into context at the start of every session; essentially the first user turn will include `CLAUDE.md`. You can also have a local `CLAUDE.local.md`, which you don't usually check into source control. Project `CLAUDE.md` you should check into source control so you can write it once and share it with your team; the local one is just for you.

**[13:00]** The kinds of things you put in `CLAUDE.md` are common bash commands, common MCP tools, architectural decisions, important files, anything you would typically need to know in order to work in the codebase. Try to keep it pretty short, because if it gets too long, it's just going to use up a bunch of context and usually isn't that useful. For example, in our codebase we have common bash commands, a style guide, and a few core files.

**[13:30]** You can also put other `CLAUDE.md` files in nested child directories, and Claude will pull them in on-demand when it works in those directories. And of course, if you're a company and want a `CLAUDE.md` shared across all different codebases managed on behalf of your users, you can put it in your enterprise root and that'll get pulled in automatically.

**[14:00]** There's a ton of ways to pull in context. `CLAUDE.md` is pulled in automatically. You can also use slash commands. That's `.claude/commands`, which can be in your home directory or checked into your project. Here we have a few examples of slash commands that we have in Claude Code itself. For example, if you're in the Claude Code repo and you see issues getting labeled, that's actually this workflow running: `label-github-issues`. We have a GitHub Action running where Claude Code runs this slash command and labels the issues so humans don't have to. It saves us a bunch of time. And of course, you can `@`-mention files to pull them into context, and `CLAUDE.md` files in nested directories get pulled in when Claude works in those directories.

**[15:00]** So give Claude more context, and it's definitely worth taking the time to tune it. You can run it through a prompt improver, consider who the context is for, whether to pull it in every time or on-demand, whether to share it with a team or keep it as a personal preference. Definitely take the time to tune it; this will improve performance dramatically if you do it right.

**[15:30]** As you get more advanced, you're going to want to think about this hierarchy of different ways to pull in everything, not just `CLAUDE.md`, but also config and permissions:
- Projects: specific to your Git repo, checked in or just for you.
- Global configs: across all your projects.
- Enterprise policies: a global config rolled out automatically to everyone on your team.

This applies to slash commands and permissions. For example, if all your employees run a certain test command, you can check it into the enterprise policies file so it's auto-approved. You can also use this to block commands. For example, if there's a URL that should never be fetched, add it to this config so an employee cannot override it and that URL can never be fetched. Convenient both to unblock people and to keep your codebase safe.

**[16:40]** Same thing for MCP servers: have an `.mcp.json` file checked into the codebase. Anytime someone runs Claude Code in your codebase, they'll be prompted to install the MCP servers and share them with the team.

**[16:57]** If you're not sure which of these to use, this is kind of an insane matrix because engineer workflows are very flexible and every company is different. I recommend starting with shared project context. You write this once and share it with everyone on the team, and you get this network effect where someone does a little bit of work and everyone benefits.

**[17:20]** There are tools built into Claude to manage this. If you run `/memory`, you can see all the different memory files getting pulled in (enterprise policy, user memory, project `CLAUDE.md`, nested `CLAUDE.md`) and edit particular memory files. When you type `#` to remember something, you can pick which memory file you want it to go to.

**[17:55]** An example of this is in our apps repo at Anthropic (where we have our web and apps code): there's a Puppeteer MCP server shared with the team via a checked-in `.mcp.json`. Any engineer working in that repo can use Puppeteer to run end-to-end tests and screenshot automatically to iterate, without every engineer having to install it themselves.

---

## Pro Tips: Terminal Keybindings & Shortcuts

**[18:30]** This is a talk about pro tips, so I want to take a quick interlude to talk about some common keybindings that people may not know. It's very hard to build for the terminal. It's also very fun, it feels like rediscovering a new design language, but terminals are extremely minimal, so sometimes it's hard to discover these keybindings. Here's a quick reference sheet:

- `Shift+Tab`: Switches you into auto-accept edits mode. Bash commands still need approval, but file edits are auto-accepted, and you can always ask Claude to undo them later. I'll do this if I know Claude's on the right track or writing/iterating on unit tests.
- `#` (pound sign): Anytime you want Claude to remember something, for example if it's not using a tool correctly, just type `#` and tell it what to remember, and it'll incorporate it into `CLAUDE.md` automatically.
- `!` (exclamation mark): Drop down to bash mode and run a command locally. The command and its output also go into the context window, so Claude sees it on the next turn. Great for long-running commands or anything you want in context.
- `@`-mention: Mention files and folders directly.
- `Esc`: Stop what Claude is doing at any time. No matter what Claude is doing, you can always safely hit `Esc`. It won't corrupt the session or mess anything up. For example, if it suggested a 20-line edit and 19 lines were perfect but 1 line should change, I'll hit `Esc`, tell it that, and tell it to redo it.
- `Esc` twice: Jump back in history.
- `--resume` / `--continue`: After you're done with a session, start Claude with `--resume` or `--continue` to pick up where you left off.
- `Ctrl+R`: Show the entire output, the same thing Claude sees in its context window.

---

## Claude Code SDK (`claude -p`)

**[20:39]** The next thing I want to talk about is the Claude Code SDK. Right after this, Sid is doing a session just across the hallway and he's going to go super deep on the SDK. If you haven't played around with this, if you use the `-p` flag in Claude, this is what the SDK is. It's the exact same SDK that Claude Code itself uses.

**[21:05]** For example, you can run `claude -p`, pass a prompt, pass `--allowedTools` (including specific bash commands), and tell it which output format you want, JSON or streaming JSON if you want to process it programmatically. We use this in CI all the time, for incident response, and in all sorts of pipelines.

**[21:35]** Just think of it like a UNIX utility: you give it a prompt, it gives you JSON, and you can pipe into it or pipe out of it. For example, you can run `git status`, pipe it into `claude -p`, and use `jq` to select the result. The combinations are endless. It's this new idea of a super-intelligent UNIX utility, and I think we've barely scratched the surface. You can read a giant log from a GCP bucket, pipe it in, and tell Claude to figure out what's interesting about the log. You can fetch data from the Sentry CLI, pipe it in, and have Claude do something with it.

---

## Parallel Sessions (Power Users)

**[22:27]** The final thing, and this is probably the most advanced use case we see. I'm sort of a Claude normie, so I'll usually have one Claude running at a time, or maybe a few terminal tabs for a few different repos. When I look at power users in and out of Anthropic, almost always they have SSH sessions and `tmux` sessions running multiple Claudes. They'll have multiple checkouts of the same repo so they can run several Claudes in parallel on that repo, or they're using `git worktree` to have isolation as they do this. We're actively working on making this easier to use, but for now, these are some ideas for doing more work in parallel. You can run as many sessions as you want, and there's a lot you can get done in parallel.

**[23:10]** So yeah, that's it. I wanted to leave some time for Q&A. There are mics on both sides, would love to answer any questions.

---

## Audience Q&A

### Q1: Hardest part of building Claude Code?
**[23:25] Audience:** Hey Boris, thanks for building Claude Code. I was wondering what was the hardest part of the implementation for you in building it?

**[23:55] Boris:** I think there are a lot of tricky parts. One part that is especially tricky is the things we do to make bash commands safe. Bash is inherently pretty dangerous, and it can change system state in unexpected ways. But at the same time, if you have to manually approve every single bash command, it's super annoying as an engineer. You can't really be productive because you're constantly approving every command. Navigating how to do this safely in a way that scales across the different kinds of codebases people have, because not everyone runs their code in a Docker container, was pretty tricky. Essentially, what we landed on is: some commands are read-only, we do static analysis to figure out which commands can be combined in safe ways, and we have a pretty complex tiered permission system so you can allowlist and blocklist commands at different levels.

### Q2: Multimodal / image support in the terminal?
**[24:48] Audience:** Hi Boris. You mentioned giving an image to Claude Code, which made me wonder if there's some sort of multimodal functionality that I'm not aware of. Are you just pointing it at an image on the file system or something?

**[25:03] Boris:** Yeah, Claude Code is fully multimodal. It has been from the start. It's in a terminal, so it's a little hard to discover. You can take an image and just drag and drop it in; that'll work. You can give it a file path; that'll work. You can copy and paste the image in, and that works too. I'll use this pretty often if I have a mock of something: I'll drag and drop in the mock, tell it to implement it, give it a Puppeteer MCP server so it can iterate against it, and it's just fully automated.

### Q3: Why a CLI tool instead of an IDE?
**[25:34] Audience:** Hey, why did you build a CLI tool instead of an IDE?

**[25:40] Boris:** Yeah, good question. I think there are probably two reasons. One is we started this at Anthropic, and at Anthropic people use a broad range of IDEs. Some use VS Code, others use Zed, Xcode, Vim, or Emacs. It was just hard to build something that works for everyone, so the terminal is the common denominator. The second thing is, at Anthropic we see up close how fast the models are getting better. I think there's a good chance that by the end of the year, people aren't using IDEs as much anymore. So we want to get ready for this future and avoid over-investing in UI and other layers on top, given how models are progressing, it may not be useful work pretty soon.

### Q4: Using Claude Code for ML modeling & research?
**[26:25] Audience:** How much do you use Claude Code for machine learning modeling and almost that AutoML experience? I was curious what the experience has been so far.

**[26:41] Boris:** Yeah, I think the question was, how much are we using Claude Code for machine learning and modeling? We actually use it for this a bunch. Both engineers and researchers at Anthropic use Claude Code every day. I think about 80% of technical people at Anthropic use Claude Code every day. Hopefully you can see that in the product and the amount of love and dogfooding that we've put into it. This includes researchers who use tools like the notebook tool to edit and run notebooks.

**[27:09] Audience:** Okay, very cool. Thank you.
**[27:12] Boris:** All right, I think that's it. Thanks!
