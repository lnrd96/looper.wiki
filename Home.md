Welcome to the Looper Wiki.

Thank you for considering contributing to the project.

Software Design Principles:
This may by completely obvious but I think it's useful to have some guiding principles in mind:
DRY (Don't Repeat Yourself): Avoid redundancy in code.
KISS (Keep It Simple, Stupid): Opt for simplicity and clarity.
Object-Oriented Design (OOD): Structure code with objects to enhance clarity and modularity.
OAOO (Once and Only Once): Ensure every piece of knowledge has a single, unambiguous representation.
Separation of Data and Code: Avoid mixing data definitions with logic.
Law of Demeter (LoD): Ensure each unit has limited knowledge about other units.
Package Cohesion (by Robert C. Martin):
- CCP (Common Closure Principle): Changes in one module lead to changes in related modules.
- CRP (Common Reuse Principle): If one module is used, others are also expected to be used.
- REP (Reuse-Release Equivalent Principle): The granularity of reuse is the granularity of release.

Most importantly, we adhere to the conventions of the JUCE framework, which encapsulates these principles.