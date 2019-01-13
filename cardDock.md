## Card Dock

![](https://i.imgur.com/GLRbKsQ.png)

allows to connect an external Card to any machine in the Network


### Methods
`bindComponent():boolean;`

binds the component in the dock to the machine that issues this command


`unbindComponent():boolean;`

unbinds the component in the dock, this can only be used by the machine the component is bound to


`getComponent();`

returns the address, type of component in the dock and the address, machine its bound to