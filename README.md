# Raw prompting
Capture useful context during this exercise by extracting context or generating a brief, that can be fed later on to other conversations

# Agent.md
It loads in full at the start of every session, which means it should hold only the things that are true every single time.
        ### Give it structure 
        with clear headers and short bullets rather than long paragraphs.
        
        ### Be specific
        since “use two-space indentation” does far more for you than “format code properly.”
        
        ### Keep it consistent
        because the moment line one and line fifty start disagreeing, the whole file gets weaker.

# Rules 
are how you keep CLAUDE.md from filling up with things that only matter some of the time. They load only when they are actually relevant, usually scoped to particular file paths.
For ex - java rules are invoked only when you are on /main/java path, typescript rules on  /main/app path

# auto memory
Claude writes it on its own, picking up build commands, debugging patterns, and the preferences it infers from your corrections. It is useful, but it is probabilistic, which means you are not fully in control of what it chooses to remember. When you want that control, a memory file you edit yourself gives it to you.
Probably relates with context extraction

# Skills
A skill is a workflow you have repeated often enough to be worth saving, and what makes it efficient is the way it loads.
Point Claude at a prompt you keep reusing, or paste in an old chat transcript, and ask it to generate the skill for you.
Ex : LinkedIn posts from session transcripts

# Hooks
When you start wanting determinism, a rule that fires every single time on a lifecycle (of what) event.
run a security scan before a task is allowed to complete, or load project context automatically whenever a session begins. On the trivial end, a fun example could be that a small sound plays every time Claude finishes a task.

# Agent
Subagents are isolated workers, each with its own context window, its own system prompt, its own tool access, and they report back to a main agent without ever talking to each other.

# Agent orchestration 
Goes a step further and let the agents message each other directly, which you want only when the work genuinely needs them to coordinate.
Subagents consume tokens, and agent teams consume far more, by some estimates seven or eight times what subagents use. The harder cost is coordination, since running fifty agents in parallel means a single failure can ripple across every one of them. The coordination problem is real enough that managing agents is quietly becoming a genuine skill in its own right.

![img.png](img.png)
