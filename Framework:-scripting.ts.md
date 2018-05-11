##### Table of Contents

* [Behavior tree nodes](#bt-nodes)
* [Defining state](#state)
* [Agents-Behavior trees](#agents)
* [User Interaction](#userinteraction)

### <a name="bt-nodes"></a>Behavior tree nodes
There are 4 behavior tree nodes when constructing a behavior tree:
* `sequence(astTicks)`  
  * astTicks is an **array** of behavior tree nodes
* `selector(astTicks)`  
  * astTicks is an **array** of behavior tree nodes
* `action(precondition, effect, ticksRequired)`  
  * precondition is a **function** that returns a boolean: **() => boolean**  
  * effect is a **function** that doesn't return anything (it is a set of statements to execute when the precondition succeeds): **() => void**
  * ticksRequired is an **integer** value specifying how many world ticks would be required for this action to return SUCCESS instead of RUNNING
* `guard(precondition, astTick)`  
  * precondition is a **function** that returns a boolean: **() => boolean**  
  * astTick is a behavior tree node

Any node and its children are executed by calling `execute(astTick)` where astTick is the tree node.

### <a name="state"></a>Defining state
* Agents  
`addAgent(agentName)`  
 Adds an agent to consider for behavior tree execution  
* Items & Location
* Variables  
 You can set and get general variables, variables scoped to an agent or variables scoped to an item

### <a name="agents"></a>Agents-Behavior trees
 `attachTreeToAgent`  
 This is used to create a mapping between an agent and its behavior tree.

### <a name="userinteraction"></a>User Interaction
The main idea behing the user interaction APIs is to allow the author to create it using behavior trees. The framework communicates the results of the user interaction to the game using the `userInteractionObject`:  
`userInteractionObject = {
  text: "",
  userActionsText: [],
  actionEffectsText: ""
}`
* `text` is where the description text for a particular scene will go.
* `userActionsText` is an **array** containing all the different texts for the actions to be presented to the user
* `actionEffectsText` is where the text describing the effect of an action the user takes will go