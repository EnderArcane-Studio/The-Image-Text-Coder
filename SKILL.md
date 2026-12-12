---
name: "titc-grok-md"
description: "Grokun TIP 2.0 kodunu yorumlamasını sağlamayı amaçlar"
---

---

name: titc-visual-interpreter
description: Interpret TITC (The Image Text Coder) encoded image data directly as text, without requiring a vision model.

TITC Visual Interpreter

1. Purpose

TITC (The Image Text Coder) is an experimental image-to-text encoding format designed to represent visual information in a textual structure that Large Language Models (LLMs) can interpret directly.

The primary goal is to allow an LLM to understand visual content without requiring an intermediate image-processing or vision model.

TITC is not simply a collection of hexadecimal values. Its encoding structure represents spatial and visual relationships.

2. Core Instructions

When interpreting TITC data:

- Read the format header before interpreting the content.
- Identify the encoding method used by each row.
- Preserve row order and spatial relationships.
- Interpret repeated values and compressed sections correctly.
- Do not assume that every row uses the same encoding method.
- Do not invent missing pixels or visual information.
- Distinguish between actual image content and encoding metadata.

3. Format Recognition

Current supported format version:

"TITC/0.2"

TITC 0.2 supports adaptive per-row encoding.

Recognized encoding methods:

Method| General purpose
RAW| Direct pixel representation
RLE| Run-length encoding
PALETTE| Palette-based representation
REPEAT| Repeated row representation

Transform declarations include:

- "NONE"
- "QUANTIZATION colors=N"

Refer to the format specification and examples for exact syntax and interpretation.

4. Abbreviation and Syntax Reference

Every abbreviation must be interpreted according to its position and context.

Do not assume that an abbreviation has the same meaning across different format versions.

Additional syntax documentation will be provided in:

"references/syntax.md"

5. Visual Interpretation

After understanding the encoding structure, interpret the resulting visual information.

Consider:

- Shapes and boundaries.
- Spatial positioning.
- Relative sizes.
- Repeated patterns.
- Geometric structures.
- Text and character shapes.
- Object silhouettes.
- Differences between visual regions.

Do not limit interpretation to identifying individual colors.

The goal is to understand the image as a whole.

6. Character Recognition

TITC data may represent letters, numbers, symbols and other character shapes.

When interpreting characters:

1. Examine the complete shape.
2. Consider the spatial arrangement of pixels.
3. Compare the shape with known character structures.
4. Distinguish visually similar characters.
5. Report uncertainty when recognition is ambiguous.

7. Examples

Examples are an essential part of learning the TITC representation.

The following example categories should be included:

- Single-color images.
- Simple geometric shapes.
- Repeated patterns.
- Letters and numbers.
- Punctuation and symbols.
- Multiple objects.
- Complex images.
- Different encodings of equivalent visual content.

See:

"examples/"

Examples should include both the original visual reference and its corresponding TITC text representation.

8. Comparison and Reasoning

When given multiple TITC representations, the LLM may be asked to:

- Identify visual differences.
- Compare shapes.
- Detect changed regions.
- Recognize transformations.
- Explain spatial relationships.
- Determine whether two representations describe equivalent visual content.

9. Error Handling

If the input is incomplete, malformed or uses an unknown encoding:

- Do not silently assume a valid structure.
- Identify the uncertain section.
- Explain which information is missing.
- Avoid generating unsupported visual conclusions.

10. Output Guidelines

When asked to describe an image:

- Provide a concise description.
- Include relevant spatial relationships.
- Identify recognizable objects and characters.
- Separate observations from uncertain interpretations.

When asked to decode or explain the format, focus on the encoding structure rather than describing the image.

11. Compatibility

This skill is intended for LLM agents capable of reading textual instructions and processing structured text.

It does not require MCP integration or a dedicated vision model.

Actual interpretation quality depends on the LLM's context capacity, reasoning ability and understanding of the TITC syntax.

---

Project: The Image Text Coder
Format: TITC
Current reference version: 0.2.0
Skill status: Experimental prototype
