+++
title = "Copilots for Isabelle"

[params]
heading = "Copilots for *Isabelle*"
lead = "Learning logical structure for a better proving experience."
+++

This project develops concepts and techniques for enhancing the capabilities of the
Isabelle proof assistant -- including AI integration (agentic integration tailored to the
Isabelle/PIDE document structure, model fine-tuning for proof generation and repair, auto-documentation
for users and developers), powerful abstractions for recursion and corecursion, automatic
generation of useful facts
("theorems for free"), and support for meta-programming (in Isabelle/ML).

A main outcome of this project has been
[PIDE AI](https://github.com/kappelmann/isabelle-pide-ai) (formerly Isabelle/PIDE MCP,
see [formalproof.ai](https://formalproof.ai)), a server that lets AI agents work with Isabelle
interactively through Isabelle/PIDE, connecting via the Model Context Protocol or plain
commands. It is very easy to install and significantly improves agent-supported
formalization in Isabelle, since it gives AI agents the prover's state after each edit
within seconds, rather than after a batch build of several minutes.
