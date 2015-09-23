* state->transition methods 1,2,3->state;  
* previous state is optimized;  
* we always need to choose a transition methods by Math.max/min{1,2,3}; 
* difference with greedy : greedy only choose current best choice, do not consider previous, so it can not guarantee optimized from the beginning.

###examples
* least coin problem;  
$1 $2 $5 dollar coin, how many coins least make x dollars  
solution: MinCoin(0) = 0, starting from making 1 dollar we say min coin number is MinCoin(1) = 1, and transition is $1 $2 $5 each change: then MinCoin(2) =  Math.min{MinCoin(2-1)+1, MinCoin(2-2)+1, MinCoin(2-5)+1}; since MinCoin(2-5) does not exist, we pass it.Then we can find MinCoin(2) = 1. so by this approach we can make sure each state is optimized from the beginning.  
   
* max gold from a m*n grid (amazon)  
Given a grid of m*n size. Each block in grid has some amount of gold.
We start from first column of the grid(any row) and we can move in 3 direction - right, right-up and right-down. 
What is the maximum amount of gold we can collect from the grid.