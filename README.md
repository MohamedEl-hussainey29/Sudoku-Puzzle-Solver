****Sudoku-Puzzle-Solver****
-----------------------------

***Description:***
The project aims to create an intelligent Sudoku puzzle solver utilising two distinct algorithms: the 
Backtracking Algorithm and the Cultural Algorithm. Sudoku is a popular number-placement puzzle in which a 
9x9 grid must be filled with digits from 1 to 9, ensuring that each row, column, and 3x3 subgrid contains all digits 
without repetition. Solving Sudoku involves exploring possible configurations and finding a combination that 
satisfies all constraints. For example, the (left) figure demonstrates a typical Sudoku puzzle, and its solution 
(right).

**Backtracking Algorithm**: The Backtracking Algorithm is a systematic approach to problem-solving, particularly 
effective for constraint-satisfaction problems such as Sudoku. It explores possible solutions incrementally, 
placing digits in empty cells and backtracking when conflicts arise. In the context of Sudoku, the Backtracking 
Algorithm will intelligently fill cells, ensuring they adhere to the puzzle's rules. 

**Cultural Algorithm**: The Cultural Algorithm (CA) is an evolutionary computation technique (similar to the 
Genetic Algorithm) that mimics the dual inheritance found in human societies, where both genetic (population
level) evolution and cultural (knowledge-based) evolution occur in tandem. In CA, two primary spaces are 
maintained: - Population Space: This is similar to conventional evolutionary algorithms, where a set of candidate 
solutions (individuals) evolves using operators like selection, crossover, and mutation. - Belief Space: This space stores accumulated knowledge (or “culture”) from previous generations; It 
guides the search process by influencing how new candidates are generated.

---------------------------------------------------------------------------------------

***Project Requirements***: 

**User Interaction**: The project will provide a user-friendly interface where individuals can input a Sudoku puzzle or select from pre-existing ones.

**Algorithm Integration**: Both the Backtracking Algorithm and the Cultural Algorithm will be implemented and integrated into the solver. Users can choose which algorithm to employ.

**Solution Visualisation**: The solver will visually display the step-by-step process of solving the Sudoku puzzle, allowing users to understand the algorithm's decision-making.

**Customisation**: Users can customise the size of the Sudoku grid (e.g., 4x4, 6x6, 9x9) to cater to various puzzle complexities.

**Performance Metrics**: The solver will provide performance metrics, such as the number of iterations, to help users evaluate the efficiency of each algorithm.
