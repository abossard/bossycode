# Empirical studies and extension methods

**Extensions beyond Naur (1985).** These sources report how developers work and describe ways to learn the design together.

## Source list

- `latoza-2006`: Thomas D. LaToza, Gina Venolia, and Robert DeLine, *Maintaining Mental Models: A Study of Developer Work Habits*, ICSE 2006.
- `sillito-2006`: Jonathan Sillito, Gail C. Murphy, and Kris De Volder, *Questions Programmers Ask During Software Evolution Tasks*, FSE 2006 (expanded in IEEE TSE 2008).
- `beck-cunningham-1989`: Kent Beck and Ward Cunningham, *A Laboratory For Teaching Object-Oriented Thinking*, OOPSLA 1989.
- `cockburn-2001`: Alistair Cockburn, commentary appended to Naur's reprint in *Agile Software Development*, 2001.
- `c2-metaphor`: Ward Cunningham's C2 Wiki *SystemMetaphor* page, quoting Eric Evans (*Domain-Driven Design*, 2003).
- `hofer-schwentner-2021`: Stefan Hofer and Henning Schwentner, *Domain Storytelling*, Addison-Wesley, 2021.

## What empirical studies show about mental models

LaToza, Venolia, and DeLine studied industrial developers and found that "current design documents are inadequate" while "face-to-face communication enjoys many advantages" (`latoza-2006 p.1`).
In their survey, 82 percent report high effort to learn "why the code is implemented the way it is" (`latoza-2006 p.8`).
73 percent report high effort to learn "whether the code was written as a temporary workaround" (`latoza-2006 p.8`).
Developers spend 42 percent of understanding time "examining the source code", 20 percent "using the debugger", and 16 percent "examining check-in comments or version diffs" (`latoza-2006 p.8`).
Use source code, tests, and `git` diffs before writing a summary.

Sillito, Murphy, and De Volder observed developers making changes. They listed "44 different kinds of questions" in "four categories" (`sillito-2006 p.1`):

1. "Finding initial focus points" (`sillito-2006 p.5`). Find a domain type or ask "Is there a precedent or exemplar for this?" (`sillito-2006 p.5`).
2. "Building on those points" (`sillito-2006 p.5`). Trace callers, what creates the objects, and what accesses the data.
3. "Understanding a subgraph" (`sillito-2006 p.5`). Find how connected types work together.
4. "Questions over groups of subgraphs" (`sillito-2006 p.5`). Compare flows and check what a change affects across boundaries.

## Collaborative inquiry methods

- **Domain Storytelling** (`hofer-schwentner-2021`): Ask the user to describe one real case with actors, work items, and numbered steps. A real case keeps the discussion specific and shows domain rules early.
- **Responsibility walkthroughs** (`beck-cunningham-1989`): List what each module does and which modules it works with. Trace one change through them. Beck and Cunningham note that "The cards are being used as props to aid the telling of a story of computation." (`beck-cunningham-1989`).

## Metaphors, predictions, and failure limits

Alistair Cockburn connects Naur's theory building to the use of metaphors in Extreme Programming (`cockburn-2001`):
"An appropriate, shared metaphor lets a person guess accurately where someone else on the team just added code, and how to fit her new piece in with it." (`cockburn-2001`).
Teams do not need one metaphor for the whole program: "They can even use multiple metaphors, if they don't find one that is adequate for the entire program." (`cockburn-2001`).

Teams had trouble when they forced one metaphor onto an entire system.
Eric Evans writes on the C2 Wiki that "System Metaphors are not useful on all projects." and that "the role of a System Metaphor could be fulfilled by a Ubiquitous Language." (`c2-metaphor`).
Test each metaphor or story against the code:

1. Match each step or image to exact files and symbols.
2. Check if the user can predict which files a change will touch.
3. Record where the comparison stops matching the code.
4. Use plain domain words when the metaphor misrepresents what the code does.
