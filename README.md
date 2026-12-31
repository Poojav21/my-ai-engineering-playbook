# Fixed-Size Text Chunking with Overlap

**Topic:** Vector Databases & RAG

**Platform:** GenAIDojo

## Problem
Split a long text into smaller chunks of a fixed size with some overlapping characters between consecutive chunks.

## Concepts Learned
- String slicing
- Python range()
- Sliding window technique
- Chunk size and overlap
- RAG preprocessing

## Approach
1. Calculate step size: `chunk_size - overlap_size`.
2. Iterate through the text using a sliding window.
3. Extract chunks using string slicing.
4. Return the list of chunks.
