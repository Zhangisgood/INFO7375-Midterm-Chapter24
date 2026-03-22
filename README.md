# Chapter 24: Five Ways Context Kills Agents

**Course:** INFO 7375 — Prompt Engineering for Generative AI  
**Author:** Junyi Zhang  
**Date:** March 2026

---

## Overview

This repository contains the demo implementation for Chapter 24 
of *Design of Agentic Systems with Case Studies*.

**Core Claim:** Agentic failures are predominantly context failures, 
not model failures. The five failure modes — Context Poisoning, 
Context Distraction, Context Confusion, Context Clash, and Context 
Rot — are mechanistically distinct and require different mitigations.

---

## Deliverables

| Item | Link |
|------|------|
| 📝 Substack Chapter | https://junyizhang2.substack.com/p/five-ways-context-kills-agents |
| 💻 Demo Notebook | Chapter24_Context_Failures_Demo.ipynb |
| 🎬 Video | https://youtu.be/21207VdA08Q |

---

## Notebook Contents

| Cell | Content |
|------|---------|
| Exp 1 | Context Poisoning — adversarial injection |
| Exp 2 | Context Distraction — attention dilution |
| Exp 3 | Context Confusion — contradictory sources |
| Exp 4 | Context Clash — conflicting directives |
| Exp 5 | Context Rot — stale cached information |
| HDN | ⚠️ Mandatory Human Decision Node |
| Mitigation | Structural separation demo |

---

## How to Run

1. Open `Chapter24_Context_Failures_Demo.ipynb` in Google Colab
2. Run all cells in order
3. Observe the Human Decision Node at Cell 7

---

## Key Architectural Argument

Architecture is the leverage point — not the model.  
By the time the model performs inference, the damage from a 
context failure has already been done. The correct interventions 
operate at the context assembly layer, before inference begins.
