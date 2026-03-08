# DSS Methodology Reference

## What is DSS?

**Deconstruct, Select, Sequence** is a learning-efficiency technique for mastering any body of knowledge quickly. Instead of reading linearly, you:

1. **Deconstruct** the material into atomic chunks
2. **Select** only the high-leverage chunks (Pareto principle)
3. **Sequence** them in optimal learning order

## Deconstruct: Chunking Rules

### What qualifies as a chunk?
- A single concept that can be explained in 1-3 sentences
- A single formula with its variables defined
- A single technique or algorithm step
- A single definition or theorem

### Chunk too big? Split it.
If explaining a chunk requires covering two distinct ideas, it's two chunks. Example:
- BAD: "Gradient descent and learning rate" (two concepts)
- GOOD: "Gradient descent update rule" + "Learning rate and convergence"

### Chunk too small? Merge it.
If a chunk is just a variable name or trivial fact, merge it into the concept it supports.
- BAD: "n is sample size" (trivial fact)
- GOOD: "Sample statistics and notation" (useful grouping)

## Select: Scoring Criteria

Rate each chunk 1-5 on three axes:

| Criterion | 1 (Low) | 3 (Medium) | 5 (High) |
|-----------|---------|------------|----------|
| **Frequency** | Rarely used | Sometimes used | Used constantly |
| **Foundation** | Dead-end concept | Some dependents | Many concepts build on this |
| **Difficulty** | Obvious/intuitive | Moderate | Common stumbling block |

**Threshold**: Keep chunks scoring >= 10. Always keep prerequisites of kept chunks.

**Typical selection rate**: 40-60% of chunks survive selection. If you're keeping more than 70%, you're not being selective enough. If less than 30%, you're likely missing important foundations.

## Sequence: Block Construction

### Block size
- 3-6 chunks per block (cognitive load limit)
- 8-15 blocks for a full study guide

### Ordering heuristics
1. **Dependency-first**: If chunk B requires chunk A, A comes first
2. **Concrete-first**: Show an example before the abstraction
3. **Simple-first**: Special case before general case
4. **Context-grouping**: Keep related chunks together to reduce mental context-switching
5. **Tool-after-concept**: Place "how to do it in code" right after "what it means mathematically"

### Block naming
Name each block with a phrase that captures the learning goal, not just a topic label:
- BAD: "Linear Regression" (too vague)
- GOOD: "Finding the Best Line" (describes what you'll learn to do)

## Common Patterns

### Math-heavy subjects
- Pair every formula chunk with an "interpretation" chunk
- Include a "computing this in code" chunk after derivations
- End with a quick-reference table

### Programming subjects
- Lead with "why" before "how"
- Include runnable code for every technique
- Pair syntax chunks with "common mistakes" chunks

### Conceptual/theoretical subjects
- Use definition-example-counterexample triads
- Include "connecting to prior knowledge" chunks
- Use analogy chunks for abstract concepts
