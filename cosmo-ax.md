**English** | [한국어](https://github.com/rhupy/rhupy/blob/main/cosmo-ax_ko.md) · [Back to profile](https://github.com/rhupy/rhupy/blob/main/README.md)

# How Cosmo AX was built

Cosmo AX is a framework for building a company's business systems, with an AI that works inside its screens.
The product is introduced at [cosmoax.pages.dev](https://cosmoax.pages.dev/). This page is the story behind it: why it was built new, what was designed differently, and where it stands today.

I built all of it alone: architecture, front end, back end, the AI layer, the design and the product site.

## Where it started

My earlier DF Framework runs the warehouse management systems of sites in four countries on a single codebase. Building and operating it taught me three things.

- **A framework that leans on the customer's database cannot go anywhere else.** When users, permissions, menus and translations live inside one customer's database, the framework belongs to that customer.
- **Permission does not end at hiding a button.** You must be able to explain afterwards who could do what and why, and to see the effect of a change before making it.
- **AI added later becomes a chat window beside the system.** For an AI to do real work, it has to come in through the same door as people and follow the same rules.

Cosmo AX is not a revision of DF. It is a new product designed with those three points as premises from the first day. The server was written from scratch, with no code carried over.

## What was designed differently

```mermaid
flowchart TB
  P["Screens for people<br/>PC · phone · handheld"]
  A["AI copilot · automation"]
  G["ActionGate<br/>decides what the AI may do"]
  S["Cosmo AX server<br/>identity · permission and scope · record"]
  C[("Core database<br/>users · roles · menus · languages · audit")]
  D["Domain adapters"]
  X[("The business database<br/>the customer already runs")]
  P --> S
  A --> G --> S
  S --> C
  S --> D --> X
```

**1. The framework owns what is its own.**
Users, sessions, roles and permissions, menus, languages, reference data and the audit trail live in the framework's core database. The customer's business data is not moved; it is reached through an adapter. Adoption therefore needs no database change, and several organizations share one core while staying isolated from each other.

**2. Every request is judged in one place, and the judgment is recorded.**
A request from a screen and a request from the AI pass the same point on the server, where the requester's permission and data scope are checked. Each organization defines its own scope dimensions (plant, department, branch). An administrator can look up why a decision came out as it did, and can replay past requests against a new policy before applying it.

**3. The AI is one more requester.**
It opens screens, fills in search conditions and prepares changes. A change runs only after a person confirms it. The AI has no permissions of its own: the permissions of the person who asked apply as they are. The sentences in its answers are compared with their sources, and a sentence without a source is dropped.

**4. The part that judges is public.**
The layer that decides what the AI may do is open source under the name [ActionGate](https://github.com/Cosmo-Loop/action-gate). It is the same code the product runs. It ships with a bench of 187 adversarial cases, and the cases it fails to stop are published as numbers. This lets anyone check the claims of a closed product.

**5. The structure is guarded by a machine.**
The server deploys as one process but is divided into modules inside, and a module that reaches into another's internals fails a check. This keeps the structure intact as a one-person product grows.

**6. It is an installable product.**
The framework ships as versioned packages, and a new project starts from a generator. Every release is verified from an empty environment: install, database setup, first organization, screen build and sign-in.

## Size today

| | |
|---|---|
| Screens | More than 200 business screens run on it, all built from the standard template and about 40 components |
| Administration | 20 core screens: users, roles, access diagnosis, policy simulation, menus, languages, reference data, logs, sessions, organizations |
| Environment | 4 languages (Korean, English, Czech, Chinese), 14 themes, PC and mobile |
| AI | Copilot, confirm-then-run, scheduled automation, conversation history, hand-off to development |
| Published | ActionGate 1.0.0 (npm, Apache-2.0), bench of 187 cases |

## An honest status

- Cosmo AX is not yet in production at a customer. It has been validated on a system connected to a real manufacturing operation's database.
- What is proven in production is the earlier DF Framework. Cosmo AX is a new product built on that experience, and I do not mix the two records.
- ActionGate's grounding check is lexical. It does not judge meaning, and that limit is written in the repository's documents.

## Technology

TypeScript · React · Next.js · Node.js · Fastify · PostgreSQL · Redis · Oracle (adapter) · Claude API

## More

- Product and real screens: [cosmoax.pages.dev](https://cosmoax.pages.dev/)
- Published code: [github.com/Cosmo-Loop/action-gate](https://github.com/Cosmo-Loop/action-gate)
