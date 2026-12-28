---
name: go-hexagonal
description: "Companion of stepwise for Go services built as ports and adapters (hexagonal architecture): the kinds of work such a service has and how each is proven, contracts as ports and dto, the skeleton on stubs as one way to join the parts. Use it inside a stepwise step (validate, decompose, plan, run, replan) when the code of the task is such a service. Not for Go code of another shape, and not a guide to package layout or naming."
---

# stepwise in a Go service built as ports and adapters

This skill makes the shared rules of stepwise concrete for one kind of code. It adds no
step and lifts no rule. Section names in quotes are those of stepwise's `common.md`.

Layout, naming and the form of a dto come from the repository or from the project's own
architecture skill. Where the code differs from what is written here, follow the code and
tell the user.

## Kinds of work

What such a service usually has. `validate` checks each row against the repository: a row
that is not there is left out, and the paths and tools are the ones found in the code.

| Kind of work | What it is | What proves the result | How it is usually checked |
|---|---|---|---|
| Pure core | Rules as functions of data; imports the standard library and the dto, nothing else | Examples on data | Table tests without doubles; the subtest carries the criterion |
| Repository | Reads and writes of one storage behind one port | Examples against the engine | An integration test if the project has them; otherwise the selection in words and reading the query. A mocked driver proves the call and not the query |
| Client or publisher | One external system behind one port | What passes the border | A fake of that system, `httptest` for HTTP; otherwise reading the calling code |
| Orchestration | A service that calls ports and the core in order | A scenario | Tests with doubles for the ports, made the way the project makes them |
| Shell | `cmd`, config, wiring, start and stop | A run | The binary starts, connects, exits with the right code |

- **One adapter is one external system behind one port.** Reading and writing the same
  tables through the same generated code is one unit.
- **Rules inside a query stay a repository**, and get criteria as examples like any other
  rule: with these rows this comes back.
- **The import list shows the kind.** A core that grew an import of a port or an adapter,
  or an adapter that began to decide, is "the unit needs code of another kind" in `run`.

## Contracts

- A contract between units is a Go signature plus what the result carries:
  `func Match(order dto.Order) []dto.DiscountMatch`; a match carries the discount and the
  reason.
- The consumer declares the interface it needs, small, on its own side, unless the project
  keeps its ports in one place. The dependency comes in through the constructor. That is
  how a test passes a double, and how two units can be built in parallel.
- Ports and dto are not a unit. The first unit built that needs them writes them.
- `go.mod`, the wiring file and generated code are shared files. Two units that change the
  same one are not parallel.

## Joining the parts

The ways listed in `common.md` all apply. For a new path of several units the choice is
usually between two of them.

**One thin case first**: one order goes from the entry point through the real query to
the visible result. It tests the contracts on real data, which stubs cannot do. Take it
when it is not certain that the data can fill the contracts.

**A skeleton on stubs** is worth its price when all of these hold:

- the path is new, and four or more units will replace the stubs;
- the user wants to run several of them in parallel;
- the contracts are certain: the tables and responses they rest on exist and were read in
  `validate`.

What it proves is the wiring. It does not prove the contracts: a stub returns what its
author imagined.

### How a skeleton is built

- It is the first unit, kind of work "shell", proven by a run: the binary starts and walks
  the whole path. It is the first to write every contract in code, so its plan fixes the
  names and the other plans wait for it. Only the owner of a root decision that the
  skeleton itself needs is planned earlier.
- It writes the ports, the dto, the wiring, and one stub per later unit. The stub of the
  orchestration calls the other stubs in the order of the real path.
- A stub is a file of its own, `<unit>_stub.go`, in the package where the real unit will
  live. It declares exactly the names and signatures of the contract, takes in its
  constructor the dependencies the contracts name, and returns a fixed valid answer.
- `decompose` lists every stub in `plan.md` under "Temporary code" with the task that
  removes it. `plan` lists the files, the signatures and what each stub returns.

### How a stub is replaced

- Delete the stub file in the commit that adds the real declaration of the contract's
  names. Earlier parts of the unit, the inner pieces nobody outside calls, leave the stub
  alone, so every commit builds.
- Files of one package are interchangeable in Go, so the callers do not change and parallel
  units do not conflict.
- When a caller has to change, the contract was wrong. That is a stop and a note, not an
  edit. One more constructor argument in the wiring is not such a case: `plan` names it as a
  departure from the card.
- A stub is not a test double. No test relies on `_stub.go`.
