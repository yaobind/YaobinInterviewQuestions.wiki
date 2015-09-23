* state->transition methods 1,2,3->state;  
* previous state is optimized;  
* we always need to choose a transition methods by Math.max/min{1,2,3}; 
* difference with greedy : greedy only choose current best choice, do not consider previous, so it can not guarantee optimized from the beginning.

###examples
* least coin problem;  
$1 $2 $5 dollar coin, how many coins least make x dollars  
  
solution: MinCoin(0) = 0, starting from making 1 dollar we say min coin number is MinCoin(1) = 1, and transition is $1 $2 $5 each change: then MinCoin(2) =  Math.min{MinCoin(2-1)+1, MinCoin(2-2)+1, MinCoin(2-5)+1}; since MinCoin(2-5) does not exist, we pass it.Then we can find MinCoin(2) = 1. so by this approach we can make sure each state is optimized from the beginning.  
   
* max gold from a m x n grid (amazon)  
Given a grid of m x n size. Each block in grid has some amount of gold.
We start from first column of the grid(any row) and we can move in 3 direction - right, right-up and right-down. 
What is the maximum amount of gold we can collect from the grid.  
  
solution: state definition, current state is the max amount of gold collected so far in the current position. transition is general 3 methods, from left, left-up, left-down. but the first column transition (state 0 to state 1) has n methods. But the most special case here is the matrix, so there will be n positions in each column, so there will be current state possibilities. so we can not deal with it like single state solution. so we do DP for each grid position (state)  

Dynamic programming O(mn) time.  
a[i][j]=max{a[i-1][j-1],a[i][j-1],a[i+1][j-1]} +a[i][j] for j=0 to n-1
and a[i][j]=0 for i<0 or i>=m  

Finally the max element in the last column is the solution.