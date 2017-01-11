Your Blog is just a contract with an inner logs memory, nothing more, so how can we give it a name?

BLOCKLOG blogs contain the variable:

`address public owner;`

Every contracts containing this variable have an associated memory on a public contract called Alpha Layer, accessible by all the people and all the contracts. (**I suggest you to always add the STANDARD _public owner_ variable in all your contracts!**)

Only the OWNER of the contract can manipulate its informations on the Alpha Layer.

Alpha Layer is an augmenting contract, BLOCKLOG exploits it as a referring database.

When you access your blog using BLOCKLOG, and you try to modify the name of your blog, you will be directly pushed to Alpha Layer Control Panel, to the memory associated to your blog address.

Just input your new blog name and you are done, close Alpha Layer and go back to your BLOCKLOG Blog (and reload the page!)