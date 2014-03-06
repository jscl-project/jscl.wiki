    < davazp`> there is a few things which need to be changed before jscl can run on node
    < davazp`> jscl uses global variables to keep values, so eval can read them later
    < davazp`> but it doesn't work with the node module system
    < davazp`> wrapping all the variables into an object would be enough probably