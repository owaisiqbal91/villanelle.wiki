##### Table of Contents

* [Behavior tree nodes](#bt-nodes)
* [Defining state](#state)
* [Agents-Behavior trees](#agents)
* [User Interaction](#userinteraction)
* [Running the world](#world)

### <a name="bt-nodes"></a>Behavior tree nodes
There are 4 behavior tree nodes (defined as type `Tick` in the code) when constructing a behavior tree:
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
The main idea behing the user interaction APIs is to allow the author to create it using behavior trees.  
Keep in mind there are 3 behavior trees that are run:
* Agent behavior trees
* User interaction behavior trees
* User action effect behavior trees  

The framework communicates the results of the user interaction to the game using the `userInteractionObject`:  
```
userInteractionObject = {
  text: "",
  userActionsText: [],
  actionEffectsText: ""
}
```
* `text` is where the description text for a particular scene will go.
* `userActionsText` is an **array** containing all the different texts for the actions to be presented to the user for this scene
* `actionEffectsText` is where the text describing the effect of an action the user takes will go  
Think of this object as something containing all the info for the current scene shown to the user. 

Following are the different building blocks to create interaction:
#### Description text
`displayDescriptionAction(text: String) : action`  
This will return an `action` node (hence the Action term in the name of the function) which you can use to combine in your interaction behavior tree. When this node is executed in the interaction behavior tree, the text given in the parameter will be filled in `text` field of `userInteractionObject`.  
#### User actions (their texts and their effects)
`addUserActionTree(text: String, effectTree: Tick) : action`
This will create a mapping internally in the framework between a user action text and the behavior tree to execute if the user selects that action. The function returns an `action` which can be used in the user interaction tree. The mapping is created only when this `action` node in the user interaction tree gets executed. The mapped behavior tree gets executed when the user selects that action (`executeUserAction(text: string)`).  
Since most of the time the effect of an action would be to just set some variables without any kind of logic, you would be requiring just an `action` in the effect tree. To remove the boilerplate of writing an `action` with all of its parameters, there is another similar function `addUserAction(text: String, effect: () => any): action` which just takes the set of statements to run on the user action and internally creates an `action` node mapping to the user action text.  
Note: Because of the way the mapping is done, you would need to have unique texts for each user action in the entire game.
#### Action effects text
`displayActionEffectText(text: string)`
This function will add the effect text to the `actionEffectsText` field of the `userInteractionObject`. This is not an `action` node like the two above, it is just a statement that can be added to your effect tree or your agent trees.  
#### Putting it together
You would create a user interaction tree like this:  
```
var userInteractionTree = guard( () => currentLocation == start,
    sequence([
        displayDescriptionAction("You are at the start location"),
        addUserAction("Move to the next location", () => { 
            currentLocation = nextLocation;
            displayActionEffectText("You moved to the next location");
        }
    )
    ])
);
addUserInteractionTree(userInteractionTree);
```
### <a name="world"></a>Running the world
* `initialize()`  
You have to call this function first so that the initial `userInteractionObject` gets populated and the first scene is shown to the user.  
Then do the following on every user action:
* `executeUserAction(text: string)`  
Call this once the user has selected an action to execute (the parameter is the text of the user action). This will run the effect tree for that action.
* `worldTick()`  
Call this to run the behavior trees for all the agents.