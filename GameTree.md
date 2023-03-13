# GameTree Class
GameTree is basically a node for a tree
- self.isRoot = isRoot
- self.children = []
- self.parent = None
- self.action = action
- self.line = line
- self.count = 0

# GameTree Methods
propagate(self, action, params) basically takes an action + any additional params, and propagates the action from node self and returns the resulting child. If the child does not exist, then it creates a new child node. The function also updates the counts in a way such that if you have some array actions, so you should basically just do

for action in actions:

    current_node = propagate(action, params)