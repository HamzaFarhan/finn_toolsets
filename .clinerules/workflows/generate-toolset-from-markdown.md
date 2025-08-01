<explicit_instructions type="generate-toolset-from-markdown.md">
<task name="Generate Toolset from Markdown">

<task_objective>
Generate a complete Python toolset implementation from a markdown specification file. Takes a toolset_mds/*_toolset.md file as input and creates a corresponding *_toolset.py file with all functions implemented using polars, following the established pattern from arithmetic_toolset.py.
</task_objective>

<detailed_sequence_steps>
# Generate Toolset from Markdown - Detailed Sequence of Steps

## 1. Parse Markdown Toolset Specification

1. Use the `read_file` tool to read the provided toolset_mds/*_toolset.md file.

2. Parse the markdown content to extract:
   - Tool category name and description
   - Individual function specifications including:
     - Function name
     - Purpose/description
     - Input parameters and types
     - Output type and description
     - Example usage

3. Create a structured list of all functions that need to be implemented.

## 2. Get Polars Documentation

1. Use the `use_mcp_tool` with context7 to resolve the polars library ID:
   ```
   server_name: github.com/upstash/context7-mcp
   tool_name: resolve-library-id
   arguments: {"libraryName": "polars"}
   ```

2. Use the `use_mcp_tool` with context7 to get relevant polars documentation:
   ```
   server_name: github.com/upstash/context7-mcp
   tool_name: get-library-docs
   arguments: {
     "context7CompatibleLibraryID": "[polars library ID from step 1]",
     "topic": "dataframe operations aggregations expressions",
     "tokens": 15000
   }
   ```

## 3. Analyze Existing Pattern

1. Use the `read_file` tool to read `arithmetic_toolset.py` to understand the existing implementation pattern.

2. Use the `read_file` tool to read `toolset_utils.py` to understand the `load_df` utility function.

3. Identify the consistent patterns:
   - Import structure
   - Function signature pattern with `RunContext[FinnDeps]`
   - Data parameter handling (DataFrame | str)
   - Error handling with `ModelRetry`
   - Documentation format
   - Return type handling

## 4. Generate Function Implementations

1. For each function identified in step 1, generate a complete implementation following the pattern:
   - Use appropriate polars operations based on the function purpose
   - Handle both DataFrame and file path inputs using `load_df`
   - Include proper error handling with `ModelRetry`
   - Add comprehensive docstrings with examples
   - Ensure correct return types (float, int, list, etc.)
   - Do not add ctx in the docstring examples. ctx is added automatically and the AI agent does not need to know about it.

2. After implementing every 5 functions, use the `smol` tool to compress the task context window.

3. Handle different function categories:
   - Column-based operations (sum, average, min, max, etc.)
   - Mathematical operations (power, sqrt, log, etc.)
   - Statistical operations (median, mode, percentile, etc.)
   - Array operations (cumsum, cumprod, etc.)
   - Weighted operations (weighted_average, variance_weighted, etc.)

4. Handle large artifacts efficiently:
   - For tools that create artifacts that may be as large as the original DataFrame, do not return the artifacts directly (inefficient)
   - Instead, add an `analysis_result_file_name: str` parameter to the function signature
   - Create a new DataFrame with the results and save it using `save_df_to_analysis_dir` from `toolset_utils.py`
   - Return the file path (`Path`) instead of the raw data
   - Examples of such functions: transformations, calculations that return arrays/series, cumulative operations, etc.

5. Distinguish between scalar and array-returning functions:
   - Scalar functions (sum, average, min, max, etc.): Return the computed value directly (float, int, list)
   - Array/DataFrame functions (power, sqrt, cumsum, transformations, etc.): Save to file and return Path

## 5. Create Complete Python Toolset File

1. Use the `write_to_file` tool to create `{toolset_name}_toolset.py` with:
   - Proper imports (polars, pydantic_ai, finn.finn_deps, finn.toolset_utils)
   - All function implementations
   - Consistent formatting and style

2. Ensure the file follows the exact same structure as `arithmetic_toolset.py`.

## 6. Validate Implementation

1. Use the `read_file` tool to review the generated toolset file for:
   - Consistent formatting
   - Proper error handling
   - Complete docstrings
   - Correct function signatures

2. Ensure all functions from the markdown specification have been implemented.

</detailed_sequence_steps>

</task>
</explicit_instructions>
