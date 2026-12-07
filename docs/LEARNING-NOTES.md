# GITA Learning Notes

A running glossary and explanation log. Each note is written in plain language, so you can return to it later.

## Phase 00 concepts

**Full-stack development.** Building both halves of an application: the *frontend* (what users see and click) and the *backend* (the server that checks rules, talks to the database and to outside services). "Full-stack" means one developer, or one team, covers both.

**Frontend.** The part running in the visitor's browser. Analogy: the shop front and its displays.

**Backend.** The part running on a server, out of the visitor's sight. Analogy: the stock room and the till, where the real checks happen.

**Server.** A computer that is always on and waits for requests. Vercel provides the servers that run GITA.

**Git.** A tool that records every change to a project as a *commit*, so you can look back, compare, or restore any earlier state. Analogy: a camera that photographs the project each time you finish a step.

**Commit.** One saved checkpoint with a message describing what changed.

**Branch.** A separate line of work. Experimental changes go on a branch, so the main line stays stable. Analogy: drafting a plan on a copy before changing the master.

**Tag.** A permanent label on one commit, such as `gita-phase-00-complete`. Tags mark approved milestones.

**GitHub.** A website that stores Git repositories online, so the work is backed up and can be shared.

**Vercel.** A hosting service that publishes websites from GitHub. When you push a change to `main`, Vercel rebuilds and republishes the live site.

**Supabase.** A service providing a PostgreSQL database, login, file storage and access rules, through one dashboard.

**PostgreSQL.** A widely used relational database. Data is stored in tables, and tables link to each other by keys. Analogy: a well-organised filing system with cross-references.

**Environment variable.** A named secret or setting, such as a database password, kept outside the code. Analogy: keeping the safe combination in your pocket, not written on the door.

## Terminal basics

The *terminal* is a text window where you type commands instead of clicking. Every command in this project will be explained before you run it, including where to run it and what result to expect.
