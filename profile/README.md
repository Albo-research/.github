<p><img src="https://raw.githubusercontent.com/Albo-research/.github/main/brand/albo-avatar-light.png" width="96" alt="Albo"></p>

# Albo AI Research Lab

**Spatial intelligence for the built environment.**

We build models that learn how people want to live and turn that into floor plans and 3D spaces an architect can build.

## Research

**Plan understanding.** Read floor plan images and CAD drawings into structured graphs: rooms, walls, doors,
windows and how they connect. This is our data engine. Every other model trains on what it reads.

**Plan generation.** Given a site boundary, a list of rooms and what a client needs, generate floor plans that
pass architectural rules: daylight, circulation, minimum sizes, privacy. A model proposes; a rules checker verifies.

**Spatial taste.** A learned space that links what people like, from photos and words, to spatial and material
properties: openness, light, warmth, materials, privacy. We also build tools to look inside that space and see why
the model placed someone where it did.

**Learning from architects.** Once a model is useful, architects use it on real projects. Every plan they accept,
edit or reject becomes a training signal, so the models improve with each project (active learning).

## First problem

Preference-conditioned floor plan generation: a boundary, a room program and a client's preferences in, a valid
plan out. We report every result on public benchmarks so others can check it.

## Repositories

| Repo | What it is |
| --- | --- |
| [datasets](https://github.com/Albo-research/datasets) | Public floor plan and interior datasets in one format, with the source and licence of every sample |

New repos open when their work starts.

## How we work

- Every claim comes with a number on a public benchmark.
- Papers, benchmarks and models are open where the data's licences allow.
- Architects test our models on real projects before we call anything done.

## Products

**Arcon** is our first product: an AI architect for design studios, built on these models.
