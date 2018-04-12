Genetic Algorithm:

1. Initializer
 input: none
 -> number of jobs / number of machines
 -> time_array
 -> size of pool
 -> 2d array of chromosomes (size of pool x number of jobs)
       -> random
       -> same number of jobs for every machine
 return: 2d array of chromosomes 
2. Selector (Evaluation)
  input: 2d array of chromosomes
  -> evaluate 2d array
  -> roulette-selection 1 parent chromosome
  -> tournament-selection 1 parent chromosome
  return: 1 chromosome (array)
3. Recombinator
  input: 2 chromosomes (array)
  -> run selector 2 times to get 2 parent chromosomes
  -> 1 point cross over and 2 point crossover
  output: 2 chromosomes (array)
  -> save kids in own array
4. Mutator
  input: 1 chromosomes (array)
  -> take child and change one chromosome with small porbability
  -> swap method
  -> random method
  return: 1 chromosomes (array)
5. Replacer
  input: child array
  -> delete-all
  -> take-best
  return: new parent array