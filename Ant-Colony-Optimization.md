Initialization
    * - open file and store in a distance-matrix (np.array,listOflists, 2-dimensions)
    * initialize pheromone matrix with size distance-matrix and values 0,01 (a pheromones on the way between to cities)
*     - number of ants 

- for each ant:
      - S set of possible cities
      - with probability p (look in the paper) choose next city
      - add the city to path of the ant (to save the way)
      - while (cities S left, that the ant didn't visit (all possbile states - cities visited))
        - with probability p (look in the paper) choose next city
        - add the city to path of the ant (to save the way)
      - end
      - ant goes to the starting city
    -end    
    - for each pheromone
      - evaporate (decrease each pheromone by a certain degree via multiplication - look in the paper)
    - end
    - for each best solution
      - intensification (increase pheromones of the best solution)
    - end

Solution Generation (parameter for number of ants)
    - for each ant:
      - S set of possible cities
      - with probability p (look in the paper) choose next city
      - add the city to path of the ant (to save the way)
      - while (cities S left, that the ant didn't visit (all possbile states - cities visited))
        - with probability p (look in the paper) choose next city
        - add the city to path of the ant (to save the way)
      - end
      - ant goes to the starting city
    -end    
   
Evaporation (parameter for evaporation)
look at algorithm above
    - for each pheromone
      - evaporate (decrease each pheromone by a certain degree via multiplication - look in the paper)
    - end


Intensification (parameter for intensification)
look at algorithm above
    - for each best solution
      - intensification (increase pheromones of the best solution)
    - end
