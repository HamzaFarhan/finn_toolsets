<explicit_instructions type="test-generated-toolset.md">
<task name="Test Generated Toolset">

<task_objective>
Create comprehensive tests for a generated Python toolset implementation and validate that all functions work correctly. Takes a generated *_toolset.py file and creates corresponding test files to validate the implementations using dummy data.
</task_objective>

<detailed_sequence_steps>
# Test Generated Toolset - Detailed Sequence of Steps

## 1. Analyze Generated Toolset

1. Use the `read_file` tool to read the generated `{toolset_name}_toolset.py` file.

2. Extract all function names and their signatures to understand:
   - Function parameters and types
   - Expected return types
   - Function purposes from docstrings
   - Required test data types

3. Use the `read_file` tool to read the original `toolset_mds/*_toolset.md` specification to understand expected behavior and examples.

## 2. Analyze Testing Pattern

1. Use the `read_file` tool to examine existing test files (like `test_vis_toolset.py`) to understand the testing pattern.

2. Use the `read_file` tool to read `test_run_context.py` to understand the test context structure.

3. Identify the consistent testing patterns:
   - Import structure (from `finn.test_run_context import RunContext`)
   - MockFinnDeps class structure
   - Test function naming conventions
   - Assertion patterns
   - Test data creation with polars

## 3. Create Test File Structure

1. Use the `write_to_file` tool to create `test_{toolset_name}_toolset.py` with:
   - Import from `finn.test_run_context import RunContext` (NOT from pydantic_ai)
   - Import the toolset functions
   - Import polars for creating test data
   - Create dummy FinnDeps class for testing

2. Test file structure should include:
   ```python
   from finn.test_run_context import RunContext
   import polars as pl
   from finn.{toolset_name}_toolset import *
   
   class MockFinnDeps:
       def __init__(self):
           self.analysis_dir = "."
           self.data_dir = "."
   
   def test_function_name():
       ctx = RunContext(deps=MockFinnDeps())
       df = pl.DataFrame({"test_col": [1, 2, 3, 4, 5]})
       result = function_name(ctx, df, "test_col")
       assert result == expected_value
   ```

## 4. Generate Test Functions

1. For each function in the toolset, create a comprehensive test function that:
   - Creates appropriate test data using polars DataFrames
   - Tests both DataFrame and file path inputs (if applicable)
   - Validates return types and values
   - Tests edge cases (empty data, single values, etc.)
   - Includes meaningful assertions

2. Handle different function categories with appropriate test data:
   - Column-based operations: Test with numeric columns
   - Mathematical operations: Test with various numeric ranges
   - Statistical operations: Test with known statistical properties
   - Array operations: Test with sequences and verify cumulative results
   - Weighted operations: Test with weights and verify weighted calculations

3. Create test data that produces predictable results for easy validation.

## 5. Run Initial Tests

1. Use the `execute_command` tool to run the test file:
   ```
   uv run test_{toolset_name}_toolset.py
   ```

2. Capture any errors or failures from the test run.

## 6. Debug and Fix Issues

1. If tests fail, analyze the errors to determine if the issue is:
   - In the test implementation (wrong expected values, incorrect test data)
   - In the toolset implementation (function logic errors)
   - In the test setup (import issues, context problems)

2. For test implementation issues:
   - Fix expected values based on manual calculations
   - Adjust test data to be more appropriate
   - Correct assertion logic

3. For toolset implementation issues:
   - Use the `read_file` tool to examine the failing function
   - Use the `replace_in_file` tool to fix implementation bugs
   - Re-run tests to verify fixes

## 7. Enhance Test Coverage

1. Add additional test cases for:
   - Edge cases (empty DataFrames, single row/column)
   - Error conditions (invalid column names, wrong data types)
   - Different data types (integers, floats, mixed types)
   - Large datasets (if performance is a concern)

2. Add tests for file path inputs:
   - Create temporary CSV files for testing
   - Test the `load_df` functionality
   - Clean up temporary files after tests

## 8. Final Validation

1. Use the `execute_command` tool to run the complete test suite:
   ```
   uv run test_{toolset_name}_toolset.py
   ```

2. Ensure all tests pass successfully with no errors or warnings.

3. Use the `read_file` tool to review the test file for:
   - Complete coverage of all toolset functions
   - Clear and meaningful test names
   - Appropriate test data and assertions
   - Proper cleanup and resource management

4. Verify that the test file can be run independently and provides clear feedback on function correctness.

## 9. Documentation and Reporting

1. Document any issues found during testing and their resolutions.

2. Report on test coverage and any functions that may need additional validation.

3. Provide recommendations for any improvements to the toolset implementation based on testing results.
</detailed_sequence_steps>

</task>
</explicit_instructions>
