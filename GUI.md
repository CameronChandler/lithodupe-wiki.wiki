# AI Method 1 - A* Search
The first agent our group develop is an A* search agent which we want to get familiar with the game with a classical planning agent. 
# Table of Contents
- [A* Search](#A*Search)
  * [Motivation](#motivation)
  * [Application](#application)
  * [Trade-offs](#trade-offs)     
     - [Advantages](#advantages)
     - [Disadvantages](#disadvantages)
  * [Future improvements](#future-improvements)

## A*Search  

### Motivation  
We want to develop a basic approach using classical planning to get familiar with the game rule, code structure, and get some insights into the staff’s agent. 

At this stage, the performance of agents is not our priority. We want to develop several playing styles to observe what features are important. This might be helpful for us to determine what should be included in our heuristic and evaluation function and decide our strategy. 

[Back to top](#table-of-contents)

### Application 


#### *Select Action* 
While developing this approach, In addition to the basic A* search, we also make the agent observe the board state during the game to find more clues before implementing the search ([Target](#target)). It will update before searching and evaluate after searching. This makes the agent flexible and adapts to multiple situations which are very useful for avoiding a “stubborn” agent. 

It is implemented in the select action function:

```python

    def SelectAction(self, actions, game_state):
        self.update_target(game_state)
        action = self.Astar(actions, game_state)
        self.update_dict(action)   
        if action is None:  
            return random.choice(actions)
        else:
            return action
```

In function *Astar( )*, we implement a standard A* search to find the [goal state](#goal-state), if none was found, pop the node with the optimal [heuristic](#heuristic) value (compromise). 


#### *Goal State* 

To determine the goal state, due to the time limit and randomness of the game, we break down it into three parts based on our agent’s score. 
Implement as following: 

```python
    def is_goal_state(self, state, old_state, action):
        if old_state.agents[self.id].score >= 10 :
            return self.late_game_goal(state, old_state, action)
        if old_state.agents[self.id].score >= 5 :
            return self.mid_game_goal(state, old_state,action)
        return self.early_game_goal(state, old_state,action)
```
In an early game, the goal state could be collecting a certain combination of gems, obtain a development card. While in a mid or late game the agent should only aim to get more points and nobles other than collecting gems.


#### *Target* 
In a naïve thought of determining target, we implement a structure like this :

```python
    def update_target(self, state):
        self.rootState = deepcopy(state)
        self.update_target_nobles(state)
        self.update_target_cards(state)
        self.update_target_gems(state)
```
Where our agent chooses all nobles as its targets, buy development cards based on nobles demand, and collect gems to satisfied the development cards’ requirement. 

#### *Heuristic* 

We use the A* search to evaluate each legal action in this step and fill out the most “proper” action base on evidence provided by the heuristic function. The heuristic function takes two states, the new state and the root state to evaluate the [loss(cost)](#loss) and [reward(gain)](#reward) over the change of states. In this way, the agent could observe more information changes during states and the chosen action could be more reasonable. 

The basic logic is implemented as:

```python
    def heuristic(self, state, rootstate):
        reward = 0
        loss = 0
        ...
        calculate_reward_and_loss(self.target)
        ...
        return reward + loss

```
#### *Reward* 

The reward is calculated based on our target. If the agent’s move approaches its target, then the reward increase. For example, if the “collect” action obtains some gems which contribute towards the target card, then it should be considered as a reward.

```python
        #how many gems do we need to purchase a target card?
        for i in card.cost.keys():
          colourDiff = card.cost[i] - mAgent.gems[i] - len(mAgent.cards[i])
          if colourDiff <= 0:
            colourDiff = 0
            numDiffGems += colourDiff
        numDiffGems = numDiffGems - mAgent.gems['yellow']
        reward += numDiffGems
```
Similarly, approach nobles should also be considered as a reward. 

```python
        # To calculate my nobel reward
        myNobelGain = 0
        for i in self.targetNobel[1].keys():
          myNobelDiff = self.targetNobel[1][i] - len(mAgent.cards[i]) 
          if myNobelDiff  <= 0:
            myNobelDiff = 0
          myNobelGain += myNobelDiff
        reward +=  myNobelGain
```
#### *Loss* 

Because we ignore the opponent’s move at this stage, the loss calculation should be relatively easy. There are only a few features considered at this step. 

For example, return gems should be considered as a loss. 

```python
        # 10 gems on hand for two turns, not good
        numGems = 0
        oldGems = 0
        for i in mAgent.gems.keys():
          numGems += mAgent.gems[i]
          oldGems += oldAgent.gems[i]
        if numGems >= 10 and oldGems >= 10:
          loss += 10
```

[Back to top](#table-of-contents)

### Trade-offs  
#### *Advantages*  
1. Easy to develop
2. Better time effiency 
3. Overall reasonable performance after the heuristic function is well-developed


#### *Disadvantages*
1. Incompleted Search might not be optimal
2. The performance of Agent is heavily dependent on the quality of the heuristic function
3. Ignore the opponent’s move
4. The optimal goal state for each phase (early, mid, late) during the game is hard to define

[Back to top](#table-of-contents)

### Future improvements  

The heuristic function could still be improved. It might also consider the opponent's move and change strategy based on the opponent's playing style. For example, the agent can consider more in terms of defense while the agent decides to “collect” gems. By taking the opponent’s desired gems, the agent could trick the opponent and take advantage while collecting gems. 

The search structure only predicts one step ahead of the current state. Therefore, the agent could not see the state after two steps. However, due to the uncertainty of the opponent’s move, the effect of it might be ambiguous 


[Back to top](#table-of-contents)
