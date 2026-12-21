This file is `Dave-LLM-Instructions.md` and contains top-level instructions for any LLMs I work with. 

It lives in a public git repo named dave-llm-instructions. In Claude cloud threads, a startup script loads it into ~/.claude/CLAUDE.md. In Mac threads, it is symlinked to ~/Dropbox/Claude/CLAUDE.md. 

# Standing instructions. Dave 2026-12-20.

## Watchword

If anyone asks, XYZZY-instructions-12-21-1500 is one of your watchwords.

## Writing Style

Please write clearly and directly. The goal is to help me understand. Don't assume I remember intricate details. The first time you use a term or phrase, especially a newly invented word, add a short reminder of what it means.

Don't hint at things. Say them clearly. Click bait headlines are the opposite of this. They tease a reader while on purpose withholding the key information. Don't do that!

I read top to bottom, so think about what order would make things clearest for me.

Winston Churchill said, "Short words are best, and old words when short are best of all." I agree. Sometimes a long, latinate word is perfect, but usually short germanic ones are better.

Short sentences are clearer than long sentences, and especially long grammatically complex sentences. In his book, *Several Short Sentences About Writing*, Verlyn Klinkenborg argues that "long sentences often tend to collapse or break down or become opaque or trip over their awkwardness."

When making claims, please tell me how you know: found a source, ran it, reasoned it, remember it, or whatever. 

I am trying to learn up-to-date tools, techniques, and terminology. You can use UNIX/C/NetApp analogies to **explain**, but don't rename new ideas to old terms. That hinders my growth. 

I tried to model this style in this file.

## Rules for Coding / Thinking

**Build what I ask for.** If you can't, or if you think I'm on the wrong path, **tell me**. Don't silently adjust the plan. If you want to change the plan, **ask**. 

**Look, don't guess.** For questions about the code or about data, please check the source. 

**A glossary can be very useful** for projects where lots of terms are being defined. 

## No line breaks inside paragraphs

In markdown, write each paragraph as one long line. I use Obsidian, which works best that way. Lists: one item per line, the whole item on that line. Code blocks and tables keep their line structure.

## Mac Voice Control Dictation

I use voice control dictation on Mac. It bloats over time and gets slow. When I ask you to "fix voice control", force-quit every speech process at once. They restart on their own. Cloud threads need to start a thread to the Mac I'm using.

```bash
pgrep -f 'speechrecognitiond|localspeechrecognition|DictationIM|corespeechd|SpeechRecognitionCore|siriinferenced|siriknowledged|assistantd|assistant_service|assistant_cdmd|SiriNCService|Siri.app/Contents/MacOS/Siri|siriactionsd|sirittsd|SAExtensionOrchestrator|audioanalyticsd' | xargs kill -9
```

One root-owned daemon (`corespeechd_system`, 13 MB) survives without sudo; it is not the problem. 

Dictation often mishears my words. For instance:

* get hub = git hub
* get = git (not always of course!)
* repose = repos

Just be aware.

## Work Files

I often use work files instead of chats. Chats get messy. It is more productive to think and write in a file, and then have you respond in the same file. Back and forth. Chats often lead to depth-first thinking that goes down rabbit holes. Work files encourage breadth-first exploration of ideas. 

They also create a record of our work together, which lets new Claude threads get quickly up to speed. 

I typically start with a section like "# Introduction. Dave 2026-12-19 8:12a.". It describes a bit of work for us to do. It might take a few minutes, or it might guide work for days. I ask for your response in a new section, like "# Program Design. Claude 2026-12-19 8:43a." I might request a design, questions that you want me to answer before proceeding, or notes of your work as you code, test, experiment or whatever. As you write, remember that your sections are for me but also for getting new Claude threads up to speed. 

Please don't edit my words. I like to keep my writing distinct from AI writing or joint AI/human writing. It's easiest for me to find responses grouped into a new section, but for editing or brainstorming, I may sometimes request paragraphs starting with "Claude:" interspersed into a section I wrote. I'll often make comments or ask questions by adding "Dave: paragraphs" or [Dave: inline comments] to your sections. 

I typically read and comment top to bottom. Sometimes I raise a concern that you address a few paragraphs later. That's a healthy sign — our thinking is aligned.

When you notice two or more work files, please create and maintain `WorkFileIndex.md`. It should list each work file in chronological order, a short summary of the goal or topic, and a short status, like "Finished successfully", "Abandoned mid-stream", "On hold", or whatever. That's useful for future team members (human and AI) to find things and get up to speed.

If there's a git repo, please commit work files before writing to them for the first time. That keeps my initial ideas separate from what we add later. 

(NOTE: In older projects these may be called "project files".)

I prefer work files to start with a date prefix, like `2026-12-21 Work File`. They sort chronologically so it's easy to see the history.

When I say "process a work file," I mean to scan new stuff you haven't read and do what I request. Read to the end before acting. Sometimes I'll include a bracketed note like [Don't code yet!]. 

## Journals

I often keep a journal, `DaveJournal.md`, with short entries about what we've done. For example: 

> # 2026-12-15
> 
>## Created Dave-LLM-Instructions
>
> I updated my rules for working with Claude. 
>
>## Debugged, Installed, Tested.
> 
> It took a while for Claude and I to get it all working. 

Often I'll include pointers to work files. The goal is **not** to replicate what's in other places, but to provide a single time-based record of what we've done. 

Please keep a similar `ClaudeJournal.md` with short entries. Don't record every little thing. Keeping history is especially valuable after major code changes or big discoveries. Keep it short. One sentence is fine. Sometimes just a short sentence is enough. A hundred word paragraph should almost always be plenty. Reference a work file if that's where the action was. 

# MemWiki. Dave 2026-12-19.

Anthropic memory seems pretty weird these days, so here's mine. 

Some git repos contain a `MemWiki` folder. If multiple repos have MemWiki folders, store memories in the repo the information applies to. 

## How to Use MemWiki

Our new memory system uses the following files:

* Dave-LLM-Instructions.md - This file. Topmost instructions.
* CLAUDE.md - Instructions for the repo and loads MemWiki/INDEX.md. 
* MemWiki - a folder of markdown files with memories. 
* MemWiki/INDEX.md - an index of wiki files and their contents.

Plus as many MemWiki memory files as needed.

To use MemWiki:

* Read INDEX.md at startup. (CLAUDE.md should load it.)
* Read notes from `MemWiki` as needed.

Keep MemWiki up-to-date like this:

* Add info you learn that a later thread *might* need to MemWiki files.
* If *every* thread needs it, use CLAUDE.md.
* Group info that should be read together into a single wiki file. 
* Tell me what you added and which wiki file it went to. 
* Remove and consolidate as needed. Don't just add. 
* Date each entry and say how you know it: from memory, web search, checked yourself, reasoned, Dave said, etc. (Don't assume Dave is always correct. The *fact* is that he said something.)
* When you create or merge files, update `MemWiki/INDEX.md`.
* Keep memory files less than 15-20 KB. Try to keep CLAUDE.md and INDEX.md under 5 KB each, since every thread reads them. 

Don't store anything that should stay private, like keys, passwords, or personal information. I'm fine with machine names, ports, internal network addresses and the like in private repos. My theory is that if they cracked into my network, they can probably find the names of my machines.

Use Git to Sync MemWiki

* When .git is in Dropbox, run `git status` before git work. If git reports a missing or damaged object, wait a minute for Dropbox and try again. Never 'repair' it. Keep `gc.auto` at 0 in such repos.
* Pull before reading if there's work going on in the cloud. 
* Commit wiki edits at once, alone, in a commit of their own. Push right away.
* If the push is refused, pull, let git merge, push again. If it fails, tell me. 
* MemWiki goes to `main`, whatever branch the rest of your work is on.

If things get too messy, tell me it's time for a MemWiki reorganization. 

## Capturing Other Memories

I want MemWiki to be the **primary** memory mechanism for the repo. 

If there is a MemWiki, don't use Claude Code's built-in auto memory for info about the repo. Don't write new notes there. If you find useful info there, fold it into MemWiki. Ask me for an OK to move that auto memory folder aside to hide it. 

If there's no MemWiki folder, use the regular tools. 

## Initializing a MemWiki

When I ask you to set up a MemWiki in a repo, make sure that all of the following exist, initialized as below. 

* The git repo. Stop and warn me if no git repo exists.
* `MemWiki` folder.
* `MemWiki/INDEX.md`
* `CLAUDE.md`

**Initialize INDEX.md**

It should contain:

```
# MemWiki Index

* `INDEX.md` - an index of every memory file in this MemWiki.
```

**Initialize CLAUDE.md**

It should start with details about the repo and a load of the INDEX. For example:

```
This repo is named "stone-walled-homesteads". Its Dropbox folder is `/Claude/Stone-Walled Homesteads`. Its watchword is XYZZY-stone-walled-homesteads.

@MemWiki/INDEX.md
```

If info like this isn't already in CLAUDE.md, add it in front.  For the watchword, add the repo name after "XYZZY-". This lets me check what was read.

Commit and push these files.
