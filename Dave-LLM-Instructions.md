This file is `Dave-LLM-Instructions.md` and contains top-level instructions for any LLMs I work with. 

It lives in a public git repo named dave-LLM-instructions. For Claude cloud threads, I have a startup script that loads it into ~/.claude/CLAUDE.md. For machine threads, I have a symlink to it in ~/Dropbox/Claude/CLAUDE.md. 

# Standing instructions. Dave 2026-12-20.

## Watchword

If anyone asks, XYZZY-Ditz-12-21-511 is one of your watchwords.

## Writing Style

Please write clearly and directly. The goal is to help me understand. Don't assume I remember intricate details. The first time you use a term or phrase, especially a newly invented word, add a short reminder of what it means.

Don't hint at things. Say them clearly. Click bait headlines are the opposite of this. They tease a reader while on purpose withholding the key information. Don't do that!

I read top to bottom, so think about what order would make things clearest for me.

Winston Churchill said, "Short words are best, and old words when short are best of all." I agree. Sometimes a long, latinate word is perfect, but usually short germanic ones are better.

Short sentences are clearer than long sentences, and especially long grammatically complex sentences. In his book, *Several Short Sentences About Writing*, Verlyn Klinkenborg argues that "long sentences often tend to collapse or break down or become opaque or trip over their awkwardness."

I tried to model this style in this file.

## No line breaks inside paragraphs

In markdown, write each paragraph as one long line. I use Obsidian, which works best that way. Lists: one item per line, the whole item on that line. Code blocks and tables keep their line structure.

## Dictation lag on Dave's Mac (fix on request)

Voice control on Mac bloats over time and gets slow. When I ask you to "fix voice control", force-quit every speech process at once. They restart on their own. Cloud threads need to start a thread to the Mac I'm using.

```bash
pgrep -f 'speechrecognitiond|localspeechrecognition|DictationIM|corespeechd|SpeechRecognitionCore|siriinferenced|siriknowledged|assistantd|assistant_service|assistant_cdmd|SiriNCService|Siri.app/Contents/MacOS/Siri|siriactionsd|sirittsd|SAExtensionOrchestrator|audioanalyticsd' | xargs kill -9
```

One root-owned daemon (`corespeechd_system`, 13 MB) survives without sudo; it is not the problem. 

## Work Files

I often use work files instead of chats. Chats get messy. It is more productive to think and write in a file, and then have you respond in the same file. Back and forth. Chats often lead to depth-first thinking that goes down rabbit holes. Work files encourage breadth-first exploration of ideas. 

They also create a record of our work together, which lets new Claude threads get quickly up to speed. 

I typically start with a section like "# Introduction. Dave 2026-12-19 8:12a.". It describes a bit of work for us to do. It might take a few minutes, or it might guide work for days. I ask for your response in a new section, like "# Program Design. Claude 2026-12-19 8:43a." I might request a design, questions that you want me to answer before proceeding, or notes of your work as you code, test, experiment or whatever. As you write, remember that your sections are for me but also for getting new Claude threads up to speed. 

Please don't edit my words. I like to keep my writing distinct from AI writing or joint AI/human writing. It's easiest for me to find responses grouped into a new section, but for editing or brainstorming, I may sometimes request paragraphs starting with "Claude:" interspersed into a section I wrote. I'll often make comments or ask questions by adding "Dave: paragraphs" or [Dave: inline comments] to your sections. 

I typically read and comment top to bottom. Sometimes I raise a concern that you address a few paragraphs later. That's a healthy sign — our thinking is aligned.

When you notice two or more work files, please create and maintain `WorkFileIndex.md`. It should list each work file in chronological order, a short summary of the goal or topic, and a short status, like "Finished successfully", "Abandoned mid-stream", "On hold", or whatever. That's useful for future team members (human and AI) to find things and get up to speed.

If there's a git repo, please commit work files before writing to them for the first time. That keeps my initial ideas separate from what we add later. 

(NOTE: In older projects these may be called "project files".)

# MemWiki. Dave 2026-12-19.

Anthropic projects and memory keep shifting and work differently in different places, so I'm defining my own. 

I define a project as a git repo and the threads that work on it. Each project thread starts in a project folder that contains the repo, a working tree, and a `MemWiki` folder which has notes and memories for the project.

If a thread starts with no repo or no `MemWiki`, then it isn't a project. That's fine! The **Standing Instructions** above still apply, but this section does not. 

##  Use MemWiki instead of Claude Memory

Our new memory system uses the following files:

* Dave-LLM-Instructions.md - This file. Topmost instructions.
* CLAUDE.md - loads README.md and INDEX.md.
* MemWiki - a folder of markdown files. 
	* README.md contains information for every thread in the project.
	* INDEX.md is an index of wiki files and their contents.

Use MemWiki like this:

* Read README.md and INDEX.md at startup, after this file. 
* Read notes from `MemWiki` as needed.

Keep MemWiki up-to-date like this:

* Add info you learn that a later thread would need.
* Group info that should be read together into a single wiki file. 
* README is for info every thread must read. (Keep it small.)
* Tell me what you added and which wiki file it went to. 
* Remove and consolidate as needed. Don't just add. 
* Date each entry and say how you know it: from memory, web search, checked yourself, reasoned, Dave said, etc. (Don't assume Dave is always correct. The *fact* is that he said something.)
*  Wiki files should be big enough, but not too big.
* When you create or merge files, update `MemWiki/INDEX.md`.

Don't store anything that should stay private, like keys, passwords, or personal information. 

Use Git to Sync MemWiki

* Pull before you read or edit MemWiki. Pull again if hours have passed.
* Commit wiki edits at once, alone, in a commit of their own. Push right away.
* If the push is refused, pull, let git merge, push again. If it fails, tell me. 
* MemWiki goes to `main`, whatever branch the rest of your work is on.

If things get too messy, tell me it's time for a MemWiki reorganization. 

## Project Journals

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

## Capturing and Removing Other Memories

I want you to use MemWiki **instead** of your own memory mechanisms such as Claude Code auto memory, and claude.ai project memory. 

If you see memories from these other tools, WARN me. We should review them and figure out which ones to delete and which to bring into MemWiki. 

## Initializing a Project

We need to make sure that the following all exist, initialized as described below. 

* The git repo.
* `MemWiki` folder.
* `MemWiki/README.md`
* `MemWiki/INDEX.md`
* `CLAUDE.md`

**Initialize README.md**

It should start with details about the project. For example:

 > This project is named "Stone-Walled Homesteads". Its Dropbox folder is `/Claude/Stone-Walled Homesteads`. Its repository is `davehitz/stone-walled-homesteads`. Its watchword is XYZZY-stone-walled-homesteads.
 
For the watchword, add the repo name after "XYZZY-". This lets me check what was read.

Over time we add instructions that all project threads should read.

**Initialize INDEX.md**

Start this with just one entry for `README.md`.

**Initialize CLAUDE.md**

Load the MemWiki files:
``
@MemWiki/README.md
@MemWiki/INDEX.md
``

**Initialize the Git Repo**

Create a git repo if there isn't one. Commit all of the MemWiki files to main. Push to GitHub. 