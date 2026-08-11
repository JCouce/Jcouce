## Javier Couce

I build product end to end in TypeScript. Lately that mostly means product with AI in it.

### Background

Ten years building product systems in JavaScript and TypeScript, across the full stack:
the interface, the API behind it, the data model, and getting it deployed.

I work across layers on purpose. Most of the problems that are expensive to fix show up
between layers rather than inside one of them, and they are easier to spot if you have
worked on both sides.

On infrastructure I go as far as the job needs. I can work in a cluster, read logs and
work out why a deploy isn't coming up. I'm not a platform specialist and I don't claim to
be one.

### Where I'm heading

Product with AI in it: semantic search and RAG, copilots inside the UI, agents that call
tools, ingestion and embedding pipelines.

The interesting part isn't calling a model, which takes an afternoon. It's knowing
whether the thing actually works. Without evaluation sets you can't tell if a change
improved retrieval or just moved it around, and you can't compare two approaches without
arguing about impressions. Building those evaluation sets is the part I care about.

### How I work

I pick tools based on the problem. Context API instead of Redux when the state lives in
one place. Canvas instead of SVG when there are hundreds of draggable objects. If the
reason stops holding, I change the tool.

I treat deployment as part of the design. Something that works locally and breaks in
production wasn't a good decision.

I measure what I can: response times, retrieval quality, bundle size. It's the only way
to know whether the last change made things better or worse.

### Stack

`TypeScript` · `Next.js` · `Node.js` · `React` · `PostgreSQL` · `pgvector` · `Prisma` ·
`Python` · `AWS` · `Docker`

### Contact

[LinkedIn](https://www.linkedin.com/in/javier-couce/) · jcoucelanga@gmail.com

The repositories below are personal projects. Most of my work is in private repositories
and on GitLab, under company accounts.
